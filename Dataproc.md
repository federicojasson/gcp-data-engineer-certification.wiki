# Dataproc

> Cloud Dataproc is a **managed Spark and Hadoop service** that lets you take advantage of open source data tools for batch processing, querying, streaming, and machine learning. Cloud Dataproc automation helps you create clusters quickly, manage them easily, and save money by turning clusters off when you don't need them. With less time and money spent on administration, you can focus on your jobs and your data.

Advantages:
- Pay by usage (second-by-second billing) and clusters can include preemptible instances.
- Quick to start, scale and shutdown clusters (around 90 seconds, on average).
- Built-in integration with other GCP services.
- Managed service.
- Migration of existing projects is easy (no need to learn specific GCP tools).

TODO: add more details?


## Web Interfaces

> Some of the core open source components included with Google Cloud Dataproc clusters, such as Apache Hadoop and Apache Spark, provide Web interfaces. These interfaces can be used to manage and monitor cluster resources and facilities, such as the YARN resource manager, the Hadoop Distributed File System (HDFS), MapReduce, and Spark. Other components or applications that you install on your cluster may also provide Web interfaces.

Two ways to **connect** to Web interfaces **securely**:
- Local port forwarding: works only for one port.
- Dynamic port forwarding: works for multiple port, but requires browser configuration to connect to a SOCKS proxy server.


## Initialization Actions

> When creating a Cloud Dataproc cluster, you can specify initialization actions in executables or scripts that Cloud Dataproc **will run on all nodes** in your Cloud Dataproc cluster immediately **after the cluster is set up**. Initialization actions often **set up job dependencies**, such as installing Python packages, so that jobs can be submitted to the cluster without having to install dependencies when the jobs are run.

TODO: add more details?


## Reference

- [https://cloud.google.com/dataproc/docs](https://cloud.google.com/dataproc/docs)
- [https://cloud.google.com/dataproc/docs/concepts/overview](https://cloud.google.com/dataproc/docs/concepts/overview)
- [https://cloud.google.com/dataproc/docs/concepts/accessing/cluster-web-interfaces](https://cloud.google.com/dataproc/docs/concepts/accessing/cluster-web-interfaces)
- [https://cloud.google.com/dataproc/docs/concepts/configuring-clusters/init-actions](https://cloud.google.com/dataproc/docs/concepts/configuring-clusters/init-actions)
