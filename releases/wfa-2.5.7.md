# WitFoo Agent (WFA) v2.5.7

**Released:** 2026-11-20

## What changed

- A node whose ClamAV image cannot be pulled starts its other containers without waiting for it. WFA keeps pulling the ClamAV image in the background, first after one minute and then at doubling intervals up to every six hours, and that schedule is kept across `wfa restart` and reboots. While the image is missing, the node status shows the ClamAV container as not_pulled, wfad logs a warning that says what the node lacks until ClamAV runs, and no automatic problem report is filed for it. The container is created at the next reconcile once its image is present.
- When an image pull fails, wfad and `wfa images` name every image that failed, not only the first. Stopping wfad while images are being pulled is a clean stop: it no longer logs that no local images are available.
- `wfa images --pull` pulls every image of the node's role and reports each one that failed. It also restarts the background schedule of each optional image it pulled, so WFA does not wait out a long retry interval after the image is in place.
- On AIO-Conductor nodes, the Conductor collectors (broker-edge, signal-server, signal-client, signal-parser, artifact-filter and artifact-exporter) start right after the Analytics NATS container and before Cassandra, so collection starts even when Cassandra is slow to start. conductor-ui still starts after the Analytics containers. Other roles keep their start order.
- On Ubuntu and Debian, the package installs /etc/needrestart/conf.d/witfoo.conf so that needrestart does not restart wfad, wfad-helper, docker or containerd after a host package upgrade; restart them in a maintenance window instead. The file is removed when the package is removed.
- The ClamAV container stops a scan after 45 seconds and reports a file that is too large or too complex to scan, instead of passing it unscanned.
- The ClamAV container restarts once after the upgrade (about 25 s while its signatures load).
- While ClamAV loads updated virus signatures (about 20 seconds, a few times a day), new scans wait; an upload that arrives then can take longer to complete.
- A configuration push that WFA wrote but whose automatic-update setting it could not apply is now reported as applied, with the error shown, so the Console no longer resends an older configuration over it.

## Install or upgrade

The packages are in the WitFoo apt and rpm repositories. An appliance with automatic updates enabled (`auto_update: true`) receives this release at its next update check.
