# WitFoo Agent (WFA) v2.5.6

**Released:** 2026-11-19

## What changed

- The low-disk check measures the filesystem that holds Docker's data: the data root Docker reports, and containerd's root when Docker uses the containerd image store, whichever has less free space (it read a fixed /docker path before). When less than 2 GB is free, wfad runs an emergency prune that removes untagged images no container uses and stopped containers that are not WitFoo containers and were created more than a day ago (their volumes are kept). It never removes a WitFoo container or a network. A prune that frees nothing is not repeated for 15 minutes, and a node whose Docker data cannot be measured logs one warning until it can. The host metric for the /docker mount reports the same filesystem the check measures.
- A WitFoo container that has exited or died is reported as down in the node status and in an automatic problem report, as a restarting or unhealthy one already is. A container that WFA is stopping, updating or starting is not reported while it does so, and one stopped on purpose with `docker stop` or `docker kill` is not reported as down.
- A new metric, docker_container_health, reports each running WitFoo container's healthcheck result: 0 no healthcheck, 1 starting, 2 healthy, 3 unhealthy.
- The Cassandra container's healthcheck runs one nodetool process per check (it ran two), so it completes in about half the time on a node with little free CPU. A Cassandra container created by an earlier WFA keeps its earlier check until WFA next recreates it.
- An automatic problem report for a graph-processor that is running but fails its healthcheck names that failure class.
- `wfa diag` checks only the endpoints the node uses. It checks the metrics address only when the node sends metrics directly with its own metrics credential, and then at the address it sends to; by default metrics travel over the WitFoo Intel connection, which `wfa diag` checks.
- On AIO, AIO-Conductor, Processing and Data nodes, and on the earlier Management and Streamer roles, `wfa configure` does not ask about local metrics and `wfa images list` does not list the Prometheus and Grafana images: these roles do not run those containers. The node's metrics endpoint is served by WFA on port 9090.
- New node.json keys, each passed only to the one container that reads it and only when it is set, so a node that leaves them out is unchanged: graph_node_ports_trim (graph-processor; false defers the one-time service-port trim of Analytics 1.2.1), graph_node_touch_seconds (graph-processor; 0 to 3600 seconds, 0 turns off the node touch cache of Analytics 1.2.1), and trusted_cdn with trusted_cdn_origin_auth (reverse-proxy; the content delivery network in front of the load balancers named in trusted_proxies: read the configuration guide before setting them). Analytics releases earlier than 1.2.1 ignore them.
- Go build toolchain 1.26.11.

## Install or upgrade

The packages are in the WitFoo apt and rpm repositories. An appliance with automatic updates enabled (`auto_update: true`) receives this release at its next update check.
