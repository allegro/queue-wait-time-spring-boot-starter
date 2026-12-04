# Queue wait time Spring Boot starter

This starter shows where work waits in a Spring Boot application. It records how
long Tomcat tasks wait for a worker, how long a `WebClient` exchange takes to
reach the point of sending a request, and how late a scheduler runs a periodic probe.

## Table of contents

- [Installation](#installation)
- [Project status](#project-status)
- [Why these metrics matter](#why-these-metrics-matter)
- [Metrics](#metrics)
  - [Queue wait time metrics](#queue-wait-time-metrics)
    - [Tomcat](#tomcat-queue-wait-time-metrics)
    - [WebClient](#webclient-queue-wait-time-metrics)
  - [Scheduler lag metrics](#scheduler-lag-metrics)
    - [Interpreting scheduler lag](#scheduler-metrics-interpretation)
- [Micrometer executor metric naming](#micrometer-executor-metric-naming)
- [Taming queues](#taming-queues)
- [Development](#development)
- [Appendix](APPENDIX.md) ([metrics](APPENDIX.md#metrics), [properties](APPENDIX.md#properties))
- [Contributing](#contributing)
- [License](#license)

## Installation

The starter requires Java 21, Spring Boot 4.2, and a Micrometer `MeterRegistry` bean.
Add the starter to your Gradle dependencies.

```groovy
implementation 'pl.allegro.tech.queuewaittime:queue-wait-time-spring-boot-starter:<version>'
```

## Project status

Allegro has tested the starter in its applications. The project is still
experimental, and its APIs, configuration properties, and metric names may
change. Validate the measurements in your own environment.

## Why these metrics matter

A client can observe a slow request even when the server reports a short
handling time. For example, a Tomcat task that waits 80 ms for a worker and
then takes 20 ms to handle contributes 100 ms to client latency. A timer that
starts when the worker picks up the task sees only the last 20 ms.

## Metrics

### Queue wait time metrics

Tomcat and `WebClient` record samples as they process traffic. Each timer covers
a different part of a request.

#### Tomcat queue wait time metrics

`executor.queue.wait.time` starts when a task is submitted to Tomcat's executor
and stops when a worker starts running it. Read it alongside
`http.server.requests` to distinguish waiting for a worker from handling a request.

| Thread model | Timer tag | What the timer measures |
| --- | --- | --- |
| Platform threads | `name=tomcat` | Time spent in the executor queue before a worker picks up the task. |
| Virtual threads | `name=tomcat-virtual-threads` | Time until the virtual thread first runs the task. For later scheduling delays, see [scheduler lag metrics](#scheduler-lag-metrics). |

On platform threads, the starter creates a [dedicated executor](src/main/kotlin/pl/allegro/tech/queuewaittime/tomcat/TomcatPlatformThreadsWebServerCustomizer.kt)
with the thread name prefix `allegro-tech-tomcat-handler-`. It reads the pool
limits from `server.tomcat.threads.max`, `server.tomcat.threads.min-spare`, and
`server.tomcat.threads.max-queue-capacity`. Applications with a separate
management port may see unexpected behavior with this executor.

```yaml
allegro-tech:
  tomcat:
    queue-wait-time:
      enabled: true # default
```

#### WebClient queue wait time metrics

Build your `WebClient` with Spring Boot's auto-configured `WebClient.Builder`
and its Reactor Netty connector (`ReactorClientHttpConnector`). The `webclient.queue.wait.time`
timer starts when the exchange is subscribed to and stops in Reactor Netty's
`doOnRequest` callback, just before the request is sent. The interval can include
time waiting for an event loop, acquiring a pooled connection, or opening a new one.

When both the server and `WebClient` use Reactor Netty, they share event-loop
threads by default. **This metric works best for diagnosing client-side delays
when the server and client use separate event-loop pools.** With shared threads,
server work can also delay an outgoing request. If that delay happens before
subscription, the timer misses it entirely.

```yaml
allegro-tech:
  webclient:
    queue-wait-time:
      enabled: true # default
```

### Scheduler lag metrics

The starter runs periodic probes on Reactor Netty server event loops, the JVM
virtual-thread scheduler, and reactive MongoDB driver event loops. The probes
run even when the application receives no requests.

| Meter | What it tells you |
| --- | --- |
| `scheduler.sample` (counter) | The number of healthy and unhealthy sampling windows. Use these counts to calculate the proportion of unhealthy windows. |
| `scheduler.lag` (timer) | How far each unhealthy gap exceeded the threshold. |

Both meters carry the `executor` tag (event-loop thread or scheduler name) and
the `type` tag (`server`, `mongo`, or `VirtualThreadDefaultScheduler`). The
counter uses `status=healthy` and `status=unhealthy`. The timer records only
`status=unhealthy`.

The [reactive MongoDB integration](src/main/kotlin/pl/allegro/tech/queuewaittime/netty/mongoclient/MongoEventLoopLagCustomizer.kt)
creates a dedicated event-loop group for the driver.

```yaml
allegro-tech:
  scheduler-lag:
    enabled: true
    interval: 10ms
```

#### Scheduler metrics interpretation

Each probe measures the gap between consecutive executions. The healthy
threshold is twice the configured interval, or 20 ms at the default interval
of 10 ms.

| Gap between probes | `scheduler.sample` | `scheduler.lag` |
| --- | --- | --- |
| At or below the threshold | Add 1 healthy window | No sample |
| Above the threshold | Add `floor(gap / interval)` unhealthy windows | Record `gap - 2 × interval` |

For example, with a 10 ms interval, a 20 ms gap counts as one healthy window.
A 67 ms gap counts as six unhealthy windows and records one 47 ms lag sample.
The probe measures when the scheduler ran it. Use profiling or tracing to find
which tasks were running between probes.

## Micrometer executor metric naming

Micrometer calls the time a task waits for an executor `executor.idle`. By
default, the starter's `MeterFilter` renames this timer to
`executor.queue.wait.time` and preserves its tags and measurements. The filter
applies to every meter named `executor.idle`, including those registered by
`ExecutorServiceMetrics.monitor(...)` for other thread pools.

To keep Micrometer's original name, disable the filter.

```yaml
allegro-tech:
  rename-executor-idle-to-executor-queue-wait-time:
    enabled: false
```

## Taming queues

When queue wait time rises, check what keeps workers busy. Common causes include
blocking I/O, slow dependencies, CPU saturation, and too few workers. Low queue
wait time can also accompany slow responses. For example, 200 workers parsing
JSON on 10 CPU cores can start their tasks promptly and still compete for CPU
time throughout execution.

If unrelated operations compete for the same workers, two forms of isolation
can help. You can combine them.

- **Bulkheads** give different workloads or dependencies separate worker pools.
  At Allegro, isolating endpoints this way has helped keep a slow endpoint from
  occupying workers that other endpoints need.
- **Staged event-driven architecture (SEDA)** divides processing into stages
  connected by queues. Each stage can have its own workers. For example,
  Allegro has moved JSON parsing to a dedicated pool.

Compare queue wait time, scheduler lag, and response time before and after a
change to see whether isolation helped. Moving a task to another queue still
draws on the same processing capacity.

When configuring isolation in your application, propagate tracing, logging MDC,
and security context across thread boundaries. Prefer your framework's context
propagation support. If you propagate `ThreadLocal` values manually, capture the
submitting thread's context, install it for the task, and restore the worker's
previous context afterward. In reactive flows, Reactor Context follows the
subscription and needs a bridge when code reads context from a `ThreadLocal`.

## Development

Run the project checks with Gradle.

```bash
./gradlew check
```

## Contributing

Feedback and fixes are welcome. Open an issue to report a problem or submit a
pull request with a fix.

## License

Copyright Allegro Sp. z o.o.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
