# Cloud Bigtable

> Cloud Bigtable is a sparsely populated table that can scale to billions of rows and thousands of columns, enabling you to store terabytes or even petabytes of data. A single value in each row is indexed; this value is known as the row key. Cloud Bigtable is ideal for storing very large amounts of single-keyed data with very low latency. It supports high read and write throughput at low latency, and it is an ideal data source for MapReduce operations.

TODO


## Replication

> Replication for Cloud Bigtable enables you to increase the availability and durability of your data by copying it across multiple zones. You can also isolate workloads by routing different types of requests to different clusters.

TODO


### Application Profiles

TODO


### Failovers

TODO


### Use Cases

| Purpose | Routing | Failover | Consistency | Single-row transactions |
| ------- | ------- | -------- | ---------------------------- | ----------------------- |
| Isolate serving applications from batch reads | Single-cluster | Manual | Read-your-writes | Yes |
| Improve availability | Multi-cluster | Automatic | Eventual | No |
| Provide near-real-time backup | Single-cluster | Manual | Strong | Yes |

TODO


## Reference

- [https://cloud.google.com/bigtable/docs/concepts](https://cloud.google.com/bigtable/docs/concepts)
