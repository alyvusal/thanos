# Architecture and Theory

Thanos is a set of components that can be composed into a highly available Prometheus setup with long term storage capabilities

Thanos provides two components that act as data sources: the Prometheus sidecar and rule nodes.

- [Components](https://thanos.io/tip/components/), [this](https://thanos.io/v0.6/thanos/getting-started.md/#components) and [this](https://thanos.io/tip/thanos/quick-tutorial.md/#components)
- [Object Storage & Data Format](https://thanos.io/tip/thanos/storage.md)

[Service Discovery](https://thanos.io/tip/thanos/service-discovery.md/#service-discovery):

- Thanos Querier needs to know about StoreAPI servers in order to query metrics from them.
- Thanos Ruler:s
  - needs to know about QueryAPI servers in order to evaluate recording and alerting rules.
  - needs to know about Alertmanagers HA replicas in order to send alerts.

Short:

- Sidecar: connects to Prometheus, reads its data for query and/or uploads it to cloud storage.
- Store Gateway: serves metrics inside of a cloud storage bucket.
- Compactor: compacts, downsamples and applies retention on the data stored in the cloud storage bucket.
- Receiver: receives data from Prometheus’s remote write write-ahead log, exposes it, and/or uploads it to cloud storage.
- Ruler/Rule: evaluates recording and alerting rules against data in Thanos for exposition and/or upload.
- Querier/Query: implements Prometheus's v1 API to aggregate data from the underlying components.
- Query Frontend: implements Prometheus's v1 API to proxy it to Querier while caching the response and optionally splitting it by queries per day.

[Detailed](https://thanos.io/tip/thanos/design.md/):

- Prometheus feeds real-time metrics into the Thanos Sidecar. It - also persists the data in Persistent Volume for a minimum of 6 - hours.
- **The Thanos Sidecar**
  - Runs as a sidecar process in the same pod as Prometheus server.
  - Implements the gRPC service on top of Prometheus’ [HTTP and remote-read APIs](https://prometheus.io/docs/querying/api/)
  - Upload metric blocks to object storage for long-term storage and allows Thanos Query to access real-time data.
    - by default, [Prometheus creates one block every two hours](https://prometheus.io/docs/prometheus/latest/storage/#on-disk-layout)
  - Monitor the configuration and Prometheus rules, to restart the server in case of changes
  - Expose metrics on the StoreAPI via gRPC API (for example Thanos Query), to query recent metrics that have not yet been sent to object storage
- **Store Gateway - aka Thanos Store**
  - fetches historical data from Object Storage for - querying.
  - It acts as a bridge to the object storage and exposes it via the StoreAPI (read-only)
  - Implements gRPC Data API: The Store Gateway leverages gRPC to implement the same data API as the Thanos Sidecar, ensuring compatibility and ease of integration
  - Acts as an API Gateway: By serving as an intermediary, it allows query nodes to access historical data seamlessly without direct interaction with the object storage.
  - A store node acts as a gateway to block data that is stored in an object storage bucket.
  - Currently, only index data is cached. Chunk data could be cached but is orders of magnitude larger in size
  - It implements the same gRPC API as data sources to provide access to all metric data found in the bucket.
  - It continuously synchronizes which blocks exist in the bucket and translates requests for metric data into object storage requests. It implements various strategies to minimize the number of requests to the object storage such as filtering relevant blocks by their metadata (e.g. time range and labels) and caching frequent index lookups.
  - By default, the Store Gateway handles all data in the object storage. However, to manage large data volumes more efficiently, it’s also possible to implement sharding
  he Thanos Query component bridges the gap between programs that use the Prometheus API to make PromQL queries (like Grafana) and the StoreAPI exposed by various Thanos components (or third-party programs that implement the StoreAPI).
  Besides providing a global view of different StoreAPIs (e.g., multiple Prometheus with a Thanos sidecar), Thanos Query offers beneficial features:
    - Metric deduplication (for high-availability Prometheus setups)
    - Automatic downsampling (to reduce the amount of raw data retrieved during a PromQL query)
    - Concurrent query management (like fanout in rabbitmq) to maximize the distributed nature of Thanos.
  - One of the standout features of the Store Gateway is its minimal local disk space requirement. It uses a small amount of disk space for caching metadata about the data stored in the object storage bucket. This cache:
    - Improves Restart Times: The cached metadata helps in speeding up the startup process after a restart.
    - Minimal Disk Usage: The cache rarely exceeds a few gigabytes, making it lightweight and easy to manage.
- **Thanos Query aka “Querier”**
  - aggregates data from Thanos Sidecar, Thanos Store and potentially other query nodes to provide a unified querying - interface.
  - gathers the data, evaluates the query and returns the result.
  - It essentially allows to aggregate and optionally deduplicate multiple metrics backends under single Prometheus Query endpoint.
  - Evaluate PromQL queries against all instances at once
  - Queriers are stateless and horizontally scalable instances that implement PromQL on top of the Store APIs exposed in the cluster
  - Automatically detect which Prometheus server needs to be contacted for given query (based on external labels) and deduplicates data collected from Prometheus HA pairs.
  - Aggregate data from any number of the different storages like: sidecar, object store (S3), another querier or ruler — anything that implements gRPC StoreAPI.
- **Thanos Query Frontend**
  - Sits in front of the Thanos Query and offers features to enhance the response times of PromQL queries:
    - Caching for results, to reuse them (even partially) in future queries.
    - Temporary error management, with a retry mechanism for fetching results.
    - On-the-fly sharding of queries for better parallelization, such as splitting a week-long query into several daily ones.
- **Thanos Compactor**
  - Key Features:
    - [Compaction](https://prometheus.io/docs/prometheus/latest/storage/#compaction): Merges smaller blocks of time-series data into larger ones, reducing the overhead during query execution. Applies retention policies
    - Downsampling: Generates lower-resolution data, which speeds up query for longer time ranges.
  - The Compactor is not in the critical path of querying or data backup, meaning it can be run as a periodic batch job or be left running to always compact data as soon as possible. For effective data processing, it is recommended to provide 100–300GB of local disk space.
  - The compactor is a singleton process that does not participate in the Thanos cluster.
- **Thanos Ruler** Evaluating recording/alerting rules outside of Prometheus.
  Typically, Prometheus oversees the management of recording and alerting rules.

  In certain scenarios, you might want to delegate this to Thanos, especially if you aim to set rules targeting metrics from two different Prometheus setups or over a retention period longer than that of Prometheus.

  This is made possible by the Thanos Rule (or Thanos Ruler), which uses metrics available on the Thanos Query to evaluate its rules. However, beware, this isn’t entirely [risk-free] as you’re adding intermediary components that could potentially become unavailable.
- **Thanos Receiver** Metric retrieval via `remote_write` (like VictoriaMetrics where sidecars can not write to S3, instead [Receiver will write it](https://thanos.io/tip/thanos/quick-tutorial.md/#components))
  In some cases, the Thanos Query might not directly reach the Thanos sidecar attached to Prometheus, e.g., in a platform on an isolated network. In such a situation, you can still use the sidecar to push metric blocks into object storage, but you lose access to the latest metrics that Prometheus hasn’t yet consolidated into a block.

  To address this, you can use the Thanos Receiver which implements Prometheus’s Remote Write API. You simply configure remote_write on the Prometheus side to send data to the Thanos Receiver, which then acts like the sidecar in placing metrics into object storage.

  ```yaml
  # prometheus config sample
  server:
  …
  …
  remoteWrite:
  - url: "http://thanos-receive:19291/api/v1/receive"
  name: thanos-receiver
  enable_http2: true
  ```

- **Thanos Tools**
  Among Thanos components, only the Compactor, Sidecar, Receive, and Ruler should have write access to the object storage. Of these, only the Compactor is authorized to delete data.
