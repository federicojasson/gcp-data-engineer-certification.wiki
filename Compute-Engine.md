# Compute Engine

TODO


## Live Migration

> Compute Engine offers live migration to keep your virtual machine instances running even when a host system event occurs, such as a software or hardware update. Compute Engine live migrates your running instances to another host in the same zone rather than requiring your VMs to be rebooted. This allows Google to perform **maintenance** that is integral to keeping infrastructure protected and reliable **without interrupting any of your VMs**.

> This is **done on a best-effort basis**; if a hardware fails completely or otherwise prevents live migration, the VM crashes and restarts automatically and a hostError is logged.

> Live migration does not change any attributes or properties of the VM itself. The live migration process just **transfers a running VM from one host machine to another host machine within the same zone**. All VM properties and attributes remain unchanged, including internal and external IP addresses, instance metadata, block storage data and volumes, OS and application state, network settings, network connections, and so on.

TODO: add more details?


## Preemptible VM Instances

> A preemptible VM is an instance that you can create and run at a much lower price than normal instances. However, Compute Engine might terminate (preempt) these instances if it requires access to those resources for other tasks. Preemptible instances are excess Compute Engine capacity so their availability varies with usage.
>
> If your applications are fault-tolerant and can withstand possible instance preemptions, then preemptible instances can reduce your Compute Engine costs significantly. For example, batch processing jobs can run on preemptible instances. If some of those instances terminate during processing, the job slows but does not completely stop. Preemptible instances complete your batch processing tasks without placing additional workload on your existing instances, and without requiring you to pay full price for additional normal instances.

Limitations:
- May be terminated at any time, depending on current conditions.
- Always terminated after running for 24 hours.
- Finite Compute Engine resources, so they might not always be available for usage.
- Cannot live migrate to a regular VM instance.
- Not covered by any Service Level Agreement.

TODO: add more details?


## Reference

- [https://cloud.google.com/compute/docs/instances/live-migration](https://cloud.google.com/compute/docs/instances/live-migration)
- [https://cloud.google.com/compute/docs/instances/preemptible](https://cloud.google.com/compute/docs/instances/preemptible)
