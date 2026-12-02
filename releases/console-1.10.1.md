# WitFoo Console v1.10.1

**Release Date:** 2026-11-30

## Summary

WitFoo Console 1.10.1 ships with WitFoo Analytics 1.2.1 and WitFoo Conductor 1.11.0. A Console behind a load balancer must name it in node.json `trusted_proxies` before upgrading (see Action required). Recent Config Changes now shows whether each node applied its recent pushes, a node settings change pushed while the appliance's configuration helper was restarting is delivered when the helper reconnects, and an interrupted database upgrade is retried at the next start instead of being recorded as done. SAML sign-in checks assertions more strictly. Upgrade recommended.

## Action required

### If you run a Console behind a load balancer

- **Name the load balancer in node.json `trusted_proxies` before upgrading.** Until it does, every node registering through the load balancer shares one self-registration and deployment-config request budget, so nodes can be delayed registering. A Console that follows a moving branch tag takes the new console-ui image automatically when it is published, so set `trusted_proxies` first.

## Improvements

- **Recent Config Changes lists settled pushes.** On a node's settings page, Recent Config Changes now lists the node's ten most recently settled pushes as well as those still pending or sent. A settled push shows as Applied; Applied, with a warning (in amber, with the warning's text); Failed; or Not resent (sent before upgrade). Before, a push left the list as soon as it was applied or failed. While a listed push is pending or sent, the list refreshes every 5 seconds, for up to 2 minutes after the page opens or after the last push.
- **A push that was written but could not apply automatic updates is recorded as applied.** When a configuration pushed from the Console to an appliance is written but the appliance's automatic-update setting cannot be applied to the host, the Console now records the push as applied and keeps the reason, instead of recording it as failed, so a newer push is no longer undone when the appliance reconnects. The Console reads this case from WFA 2.4.4 to 2.5.5 and from WFA 2.5.6 and later. The node settings page shows such a push as "Applied, with a warning", with the reason. Action: none.
- **A node settings change is delivered after the helper restarts.** A node settings change pushed while the appliance's configuration helper was restarting is now delivered when the helper reconnects. If a newer change of the same kind was pushed in the meantime, only one change of that kind is resent at each reconnection, normally the newer one. A resent push does not overwrite a setting that a newer push, already confirmed by the appliance, carries, but it can overwrite a change made on the appliance itself since that push (see Known limitations).
- **Interrupted database upgrades.** A Console database upgrade step that fails is now retried at the next start instead of being recorded as done; until it succeeds, the Console does not start.

## Security

This release includes security hardening. The changes that affect operators are listed under Action required and Upgrade.

- **Single sign-on:** SAML sign-in validates assertions more strictly.
- **Dependencies:** the Console UI's web framework (SvelteKit 2.70.4), chart library and HTML sanitizer (DOMPurify 3.4.17) are updated, clearing known advisories. Console 1.10.1 is built with Go 1.26.11, clearing known Go standard-library advisories.

## Upgrade

Behaviour that changes on upgrade without any action on your part:

- **Pushes made before the upgrade are not resent.** A one-time Console migration runs at the upgrade and marks every push that is `sent` with no acknowledgement at that moment as `expired`; `pending`, `acked` and `failed` pushes are untouched. On a node's settings page, those pushes show as "Not resent (sent before upgrade)". This matters because before the 1.2.0 platform release (Console 1.10.0) an acknowledgement that arrived before the push was recorded was dropped ("Config ack for unknown request ID"), so a Console upgraded from a 1.1.x platform release can hold pushes still marked `sent` that the appliance applied long ago; resending them would set a field changed on the appliance since back to the older Console value. A push made from 1.10.1 on is resent until it is acknowledged (at most one unacknowledged push of a kind is resent at each reconnection, and none while a pending push of that kind is sent).
- **Node config status.** The Console's node config status (`GET /api/v1/nodes/:uuid/config/status`) also returns the node's ten most recently settled pushes (applied, failed or not resent), not only pending and sent ones. Check anything that reads that endpoint.
- **SAML sign-in.** If SAML sign-in to the Console fails after the upgrade, check that your identity provider sends complete, standards-conformant assertions.

## Known limitations

- **A resend can overwrite an appliance-side change.** A resent push can overwrite a change made on the appliance itself since that push (node.json, or `wfa configure`, which resets `branch` and `profile`): the rule that skips superseded pushes reads only later acknowledged Console pushes and cannot see an appliance-side change.
- **Node Configuration on a node's Settings tab.** The Node Configuration form does not load the node's current settings. Each time the Settings tab of a node's page is opened, its fields show the same fixed starting values, and Apply Node Config sends all fourteen of them, so applying a change to one field also writes every other field to the node with the value shown on the form. The Branch list offers only Stable and Beta, and the Profile list only Production and Development. A change applied from the form is written to the node's `/witfoo/configs/node.json`; apart from Auto Update, do not expect it to take effect before the node's WFA service restarts (`wfa restart`). To change one setting, edit it in `/witfoo/configs/node.json` on the node as root and run `wfa restart`, which stops and recreates every container on the node. If the edited file is not valid JSON, the WFA service does not start.
- **Operational Settings on a node's Settings tab.** Apply Operational Settings changes nothing on the node: the node acknowledges the push without applying it, so Recent Config Changes can show it as Applied.

## Platform Release Context

WitFoo Console 1.10.1 is released together with [WitFoo Analytics 1.2.1](1.2.1.md) and [WitFoo Conductor 1.11.0](conductor-1.11.0.md).

## Component Versions

| Component | Version |
|-----------|---------|
| console-ui | 1.10.1 |
