# 10 — Scalability and Performance Design

Capture concurrency, request mix, data volume/growth, peaks, latency objectives, throughput, and cost limits. Mark unknowns rather than inventing traffic.

Consider CPU, memory, storage IOPS, network, database connections, queue depth, provider quotas, and hot keys. Profile and load-test before scaling. Strategies include vertical/horizontal scaling, partitioning, read replicas (accounting for lag), and asynchronous work.

Set budgets for critical journeys. Use pagination, efficient queries, justified indexes, payload limits, and bounded concurrency. Avoid N+1 access and unbounded fan-out. Benchmark representative workloads and realistic data; test peak/soak behavior and tail latency. Record environment, method, baseline, result, and limitations. Evaluate lifecycle cost, not infrastructure price alone.
