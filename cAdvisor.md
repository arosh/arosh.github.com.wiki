## cAdvisor

https://github.com/google/cadvisor/blob/v0.44.1/metrics/prometheus.go#L363

| name | description |
| ---- | ----------- |
| container_memory_cache | ContainerStats.Memory.Cache
| container_memory_failcnt | ContainerStats.Memory.Failcnt
| container_memory_failures_total | ContainerStats.{ContainerData.Pgfault,ContainerData.Pgmajfault,HierarchicalData.Pgfault,HierarchicalData.Pgmajfault}
| container_memory_mapped_file | ContainerStats.Memory.MappedFile
| container_memory_max_usage_bytes | ContainerStats.Memory.MaxUsage
| container_memory_rss | ContainerStats.Memory.RSS
| container_memory_swap | ContainerStats.Memory.Swap
| container_memory_usage_bytes | ContainerStats.Memory.Usage
| container_memory_working_set_bytes | ContainerStats.Memory.WorkingSet

https://github.com/google/cadvisor/blob/v0.44.1/container/libcontainer/handler.go#L801

| name | all | v1 | hierarchy | v2unified |
| ---- | ----------- | -- | --------- | --------- |
| ContainerStats.Memory.Cache | | Stats["cache"] | Stats["total_cache"] | Stats["file"]
| ContainerStats.Memory.Failcnt | Usage.Failcnt
| ContainerStats.ContainerData.Pgfault | Stats["pgfault"]
| ContainerStats.ContainerData.Pgmajfault | Stats["pgmajfault"]
| ContainerStats.HierarchicalData.Pgfault | Stats["pgfault"]
| ContainerStats.HierarchicalData.Pgmajfault | Stats["pgmajfault"]
| ContainerStats.Memory.MappedFile | | Stats["mapped_file"] | Stats["total_mapped_file"] | Stats["file_mapped"]
| ContainerStats.Memory.MaxUsage | Usage.MaxUsage
| ContainerStats.Memory.RSS | | Stats["rss"] | Stats["total_rss"] | Stats["anon"]
| ContainerStats.Memory.Swap | | Stats["swap"] | Stats["total_swap"] | SwapUsage.Usage - Usage.Usage
| ContainerStats.Memory.Usage | Usage.Usage
| ContainerStats.Memory.WorkingSet | | Usage.Usage - Stats["total_inactive_file"] | Usage.Usage - Stats["total_inactive_file"] | Usage.Usage - Stats["inactive_file"]

* https://github.com/opencontainers/runc/blob/v1.1.1/libcontainer/cgroups/fs/memory.go#L142
* https://github.com/opencontainers/runc/blob/v1.1.1/libcontainer/cgroups/fs2/memory.go#L76

| name | v1 | v2 |
| ---- | -- | -- |
| Usage.Usage | memory.usage_in_bytes | memory.current |
| Usage.MaxUsage | memory.max_usage_in_bytes |
| Usage.Failcnt | memory.failcnt |
| SwapUsage.Usage | memory.memsw.usage_in_bytes | memory.current + memory.swap.current |

### Web 情報

* https://github.com/kubernetes/kubernetes/issues/43916
* https://community.ibm.com/community/user/aiops/blogs/riley-zimmerman/2021/07/02/memory-measurements-complexities-part2
* https://mihai-albert.com/2022/02/13/out-of-memory-oom-in-kubernetes-part-3-memory-metrics-sources-and-tools-to-collect-them/
* https://www.magalix.com/blog/memory_working_set-vs-memory_rss
* https://stackoverflow.com/questions/65428558/what-is-the-difference-between-container-memory-working-set-bytes-and-contain
* https://blog.freshtracks.io/a-deep-dive-into-kubernetes-metrics-part-3-container-resource-metrics-361c5ee46e66
* https://faun.pub/how-much-is-too-much-the-linux-oomkiller-and-used-memory-d32186f29c9d
