# WitFoo Agent (WFA) v2.5.8

**Released:** 2026-11-29

## What changed

- At every start, on `wfa certs --refresh` and on a trust reset, WFA removes certificate files that earlier releases installed and rebuilds the CA trust bundle without them. They are removed from /witfoo/certs, from the CA bundle, and from the copy of the bundle that earlier releases gave dockerd for the Console registry, and the peer records that name them are removed too. On a Console-registry node, WFA then gives dockerd the current bundle.
- A dockerd trust file for another registry host that also holds other certificates is kept, and the log names it so the operator can remove the old certificate from it. This includes the copy an earlier release wrote for a former Console host, on a node that has since left Console mode or moved to another Console host or port.
- What else the first 2.5.8 start does depends on the configuration. With no customer certificates (the default), the node signs a new server pair and client pair with its own local CA, and trusts that CA.
- With a customer CA only, the CA is used and trusted beside the node's local CA, and the node signs its own server and client pairs with the local CA.
- With a customer CA and both pairs, the customer's files are used. The node's local CA is kept and trusted, so peers that recorded it while the node ran on generated certificates keep accepting it if the node goes back to them.
- A certificate configured without its key, or a key without its certificate, is refused. A refusal writes no customer or generated file; files an earlier release installed are still removed, and the bundle is rebuilt without them. If the node has a working certificate set, it keeps that set. The refusal is logged at ERROR, and the node status report carries it as cert_refresh_failed. System Health does not show it yet.
- On a node upgrading from 2.5.7, the earlier release's set has just been removed, so there is usually nothing left to run on: WFA stays running, starts no services, and logs the certificate problem at ERROR until node.json is fixed. It picks up the fix by itself: it re-reads node.json, retrying every 5 seconds at first and at most every minute. No restart is needed. Until then the node status report carries the problem as cert_refresh_failed; System Health does not show it yet.
- A path in node.json to one of the files WFA writes in /witfoo/certs (server.crt, ca.crt, client.key and the like) is ignored with a warning, and WFA generates that file. A customer file kept in /witfoo/certs under another name, or in a folder inside it, is used as before.
- A CA file must be a PEM file that holds only certificates. A key, or a certificate stored as DER without PEM armour, is refused. A CA certificate WFA's own checks cannot read (a legacy root with a negative serial, for example) is passed through, as it was on 2.5.7; a node's own server or client certificate must be one WFA can read, so that it can be matched with its key.
- A trust reset now reads node.json as it is at that moment, so a fixed node.json is used without a restart.
- A 2.5.8 node refuses a peer that still presents a certificate an earlier release installed, and the log asks the operator to upgrade WFA on that peer. A 2.5.7 peer logs "Peer CA fingerprint CHANGED" for an upgraded node only when it recorded that node while the node served a certificate an earlier release installed; it then keeps trusting the CA it recorded, and does not add the node's new CA, until the peer is upgraded or the new CA is accepted on it (`wfa certs --accept-peer` and then `wfa certs --refresh`, or `wfa trust reset-all`).
- `wfa certs --refresh` and a trust_reset job now restart every container on the node, Cassandra included. The node's generated certificates are re-issued at each refresh, and the containers must reload them.
- What 2.5.8 recognises as an earlier release's material: a file byte-equal to one an earlier release installed, and any of that material in a standard PEM block or as a raw DER file, whether found by its DER bytes or by its public key, alone or in a chain or bundle. Building a certificate file by hand from the old /witfoo/certs files is not supported.
- A reboot requested from System Health in the Analytics UI now completes. It runs in its own systemd unit, so stopping wfad during the reboot no longer stops the reboot.
- On RHEL-family nodes, a reboot requested from System Health now runs `dnf upgrade -y`. Before, it always ran apt.
- apt runs without prompts during a reboot and keeps the node's own version of any changed configuration file that dpkg manages.
- `apt update` is stopped after 15 minutes, and the reboot goes ahead.
- If the reboot itself fails, the services it stopped are started again.
- When the reboot unit cannot be started, the node status report carries reboot_start_failed. System Health does not show it yet.
- On a Console node, the trusted_proxies list in node.json is now passed to console-ui as WF_TRUSTED_PROXIES (each entry trimmed, blank entries dropped), only when the list has a non-blank entry. A console-ui that reads it (Analytics 1.2.1 and later) takes the client address from the X-Forwarded-For header of those load balancers; earlier console-ui releases ignore it. That console-ui also reads node.json trusted_proxies itself when WF_TRUSTED_PROXIES is not set, under any WFA. On a Console node that sets trusted_proxies, the console-ui container is created again once after the upgrade; a Console node that leaves it unset is unchanged.
- The agent is built with updated libraries: NATS server 2.12.12, NATS client 1.51.0, golang.org/x/crypto 0.57.0, golang.org/x/net 0.60.0 and OpenTelemetry 1.47.0.

## Install or upgrade

The packages are in the WitFoo apt and rpm repositories. An appliance with automatic updates enabled (`auto_update: true`) receives this release at its next update check.
