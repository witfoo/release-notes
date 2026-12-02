# WitFoo Conductor v1.11.0

**Release Date:** 2026-11-30

## Summary

WitFoo Conductor 1.11.0 ships with WitFoo Analytics 1.2.1. The syslog exporter can send over TCP and TLS as well as UDP, and a UDP syslog exporter whose server is a host name now sends to that host. Slack notifications are sent as plain text, the Container Status tab shows an unhealthy container as unhealthy, and an interrupted database upgrade is retried at the next start instead of being recorded as done. The Google Cloud SCC connector accepts only a Google API host over https, and a host saved for the AWS GuardDuty or AWS Security Hub connector or for a flow puller is ignored (see Action required). SAML sign-in checks assertions more strictly. Upgrade recommended.

## Action required

### If you use the Google Cloud SCC, AWS GuardDuty or AWS Security Hub connectors

- **Google Cloud SCC.** The connector now accepts only `https://<name>.googleapis.com` on port 443, and leaves the default when the field is empty. A saved host without `https://`, on another port, or outside `googleapis.com` stops the connector at setup with a message naming the problem. Private Service Connect endpoints (`*.p.googleapis.com`) and sovereign-cloud hosts are refused at setup; use the public endpoint. The appliance must resolve Google's API host names (`*.googleapis.com`) through its own DNS, even when it reaches them through an HTTPS proxy, and the answer must be a public address. An appliance that can resolve public names only through its proxy, or whose DNS maps `googleapis.com` to an internal address, cannot fetch SCC findings with this release.
- **AWS GuardDuty and AWS Security Hub.** A `host` saved through either form is ignored: the standard regional address is used (`amazonaws.com.cn` for a China Region). A FIPS endpoint or a VPC endpoint named by its own address is no longer reachable through these two connectors.

## New Features

- **Syslog export over TCP and TLS.** The syslog exporter can send over TCP and TLS (RFC 5425) as well as UDP, with protocol, framing, queue and TLS settings on its form and a Google SecOps forwarding how-to. Its label changes from **UDP Syslog** to **Syslog (UDP, TCP, TLS)**, and existing UDP connectors keep working unchanged. Octet-counted framing is recommended (see Known limitations).

## Improvements

- **Container Status shows unhealthy containers.** The Container Status tab shows "Running (unhealthy)" on nodes running WFA 2.5.5 or later (WFA 2.5.0 to 2.5.4 also send the list); nodes whose WFA does not send it show the state as before.
- **NetFlow and IPFIX.** The UDP/2055 description now says WFA 2.5.0 and later publish UDP/2055 and names WFA 2.5.5 or later as the installable floor. The Conductor Docker Compose files now publish `2055:2055/udp` on the signal server, so you no longer add it by hand; whether the listener runs is still set in the Conductor UI.
- **Flow pullers.** A `host` key in a saved OCI, AWS or GCP flow-puller setting is ignored. The AWS VPC flow puller now accepts a China Region's `amazonaws.com.cn` queue URL, and refuses a queue URL whose domain is not its Region's.
- **Interrupted database upgrades.** A Conductor database upgrade step that fails is now retried at the next start instead of being recorded as done; until it succeeds, the Conductor UI does not start. A Conductor whose sign-in stopped working after an interrupted earlier upgrade recovers at its first 1.11.0 start.
- **Parsers 1.2.2.** The parser set is the same as in Parsers 1.1.0 (released with Conductor 1.10.0); the parser service is rebuilt with updated dependencies. Nothing to set.

## Fixes

- **UDP syslog export to a host name.** A UDP syslog exporter whose server is a host name now sends to that host. Before, a host name was not resolved and the datagrams went to the Conductor host itself (or, with masquerading on, every message failed).
- **Slack notifications are sent as plain text.** Conductor's agent alerts and the Slack channel test are now sent as plain text, and text longer than Slack allows is shortened. Desktop and mobile notifications show only the first line (the event type and message); the details and agent lines appear in the message in the channel. The event type is no longer bold, and the details and agent lines are no longer monospace.

## Security

This release includes security hardening. The changes that affect operators are listed under Action required and Upgrade.

- **Single sign-on:** SAML sign-in validates assertions more strictly.
- **Dependencies:** the Conductor UI's web framework (SvelteKit 2.70.4), chart library and HTML sanitizer (DOMPurify 3.4.17) are updated, and the NATS server library built into the broker edge, OpenTelemetry and the Go networking and cryptography libraries are updated, clearing known advisories. Conductor 1.11.0 is built with Go 1.26.11, clearing known Go standard-library advisories.

## Upgrade

- **SAML sign-in.** If SAML sign-in to the Conductor UI fails after the upgrade, check that your identity provider sends complete, standards-conformant assertions.
- **Connector addresses.** Check the Google Cloud SCC, AWS GuardDuty and AWS Security Hub connectors after the upgrade (see Action required).
- **WFA appliances.** The current WFA release is 2.5.8.

## Known limitations

- **Syslog over TCP and TLS.** Messages sent in the moments before a syslog receiver restarts or crashes can be lost: syslog over TCP and TLS has no acknowledgement from the receiver. Octet-counted framing is recommended; with newline framing, an rsyslog receiver needs `supportOctetCountedFraming="off"` on its input.

### Conductor 1.10.0 known limitations resolved in 1.11.0

- **Syslog export is UDP only:** syslog export now works over TCP and TLS as well as UDP.
- **The Container Status tab shows run state only:** it now shows an unhealthy container as unhealthy, on nodes whose WFA sends the list.
- **NetFlow and IPFIX on Docker Compose:** the Conductor compose files publish UDP 2055.

## Platform Release Context

WitFoo Conductor 1.11.0 ships as part of the 1.2.1 platform release. See [WitFoo Analytics 1.2.1](1.2.1.md) and [WitFoo Console 1.10.1](console-1.10.1.md).

## Component Versions

| Component | Version |
| --- | --- |
| signal-server | 1.11.0 |
| signal-client | 1.11.0 |
| signal-parser | 1.2.2 |
| artifact-filter | 1.11.0 |
| artifact-exporter | 1.11.0 |
| broker-edge | 1.11.0 |
| conductor-ui | 1.11.0 |
