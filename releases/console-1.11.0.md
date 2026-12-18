# WitFoo Console v1.11.0

**Release Date:** 2026-12-18

## Summary

WitFoo Console 1.11.0 ships with WitFoo Analytics 1.2.2 and WitFoo Conductor 1.12.0. The Node Configuration form now sends only the fields you set, after you confirm them, and the Operational Settings tile is removed.

## Action required

### If you push node settings from the Console

- On upgrade, the Console expires every queued push that holds the fourteen fields the 1.2.1 form always sent, and every queued Operational Settings push, so a node that reconnects is not reset to the form's fixed values. A deliberate fourteen-field push that you made through the API is expired too: push it again. The expiry is in the audit log.

## Improvements

- **The Node Configuration form sends only what you set.** Every field now starts as "Keep current (not sent)"; only the fields you set are sent; Apply is disabled until you set one, and it opens a confirmation that lists exactly which keys and values will be sent, whether they go now or wait until the node connects, and that every change except Auto Update takes effect when the node's WFA service next starts. Cancel sends nothing. Reverse Proxy Protocol and Artifact Retention are removed from the form because no service on the node reads them. Two pushes queued for one node by the same operator are merged into one, the later value of a key winning. The Branch list on a node's Settings tab now offers stable, beta, staging, lab and main (1.2.1 offered stable and beta there; the Deployment Config wizard already offered all five), and pushing a node setting needs the Console's Admin role (unchanged). Choosing lab or staging shows the warning "Pre-release channel, for WitFoo support and testing only. Don't use it on a production node." beside the list (the Deployment Config wizard shows it too); stable, beta and main show nothing.
- **Operational Settings is removed.** No version of WFA applies operational settings, so the tile is gone, and the Console API answers a push to `/api/v1/nodes/:uuid/config/operational` with 400 `operational_settings_unsupported` and stores and sends nothing.
- **Recent Config Changes says what a push did.** A push now reads "Applied" only when the node's acknowledgement names WFA 2.5.9 or later; WFA 2.5.9 and later name their version in every acknowledgement, and WFA 2.5.8 and earlier do not. "Saved on node; not configured on the host" shows when automatic updates could not be set up on the host, and every other node.json field reads "Saved on node - takes effect after restart". An acknowledgement that does not name a WFA version (WFA 2.5.8 and earlier) never reads "Applied": an Auto Update push to such a node reads "Saved on node; host result not reported by this agent version".

## Security

The operator-visible change is listed under Upgrade (SAML sign-in).

- **Single sign-on:** the third-party libraries behind SAML sign-in (the XML library etree and the signature library goxmldsig) are updated to fix published advisories (see Upgrade).
- **Dependencies:** the third-party libraries behind HTTP handling (golang.org/x/net and the x modules it brings) are updated to fix published advisories. Console 1.11.0 is built with Go 1.26.12, which fixes five published standard-library advisories (net/http, IDNA, media-type and multipart handling). The Console web interface takes the matching web dependency updates as build-time packages; the charts library (`@carbon/charts` 1.27.27, unchanged from 1.2.1) compiles its own DOMPurify 3.4.17 into it, so it still carries that copy.

## Upgrade

Behaviour that changes on upgrade without any action on your part:

- **Queued pushes.** At its first start, the Console expires queued node pushes that hold the fourteen fields the 1.2.1 form always sent, and queued Operational Settings pushes (see Action required); a column is added to its pending push table.
- **SAML sign-in.** The updated XML library bounds nesting depth and escapes text it used to pass through, so a very deeply nested SAML document can now be refused where it was accepted before.

### Rollback

No rollback of 1.2.2 has been tested.

- **Console 1.11.0.** Its two start-up steps leave nothing to undo: queued pushes that were expired stay expired (a 1.2.1 Console does not deliver them either, so push again if you still need one), and the added column in the pending push table is left in place, which a 1.2.1 Console does not read. No data step is needed. The 1.2.1 Console ignores the acknowledgement field the 1.2.2 Console adds.

## Known limitations

- **Console node settings.** The Node Configuration form still does not load a node's current values, so it cannot show them. Apart from Auto Update, a change takes effect when the node's WFA service next restarts. Operational settings are not applied by any WFA version.
- **A resend can overwrite an appliance-side change.** A resent push can overwrite a change made on the appliance itself since that push (node.json, or `wfa configure`, which resets `branch` and `profile`): the rule that skips superseded pushes reads only later acknowledged Console pushes and cannot see an appliance-side change.
- **One standard-library advisory is not cleared.** One advisory in Go's encoding/json (GO-2026-7038) has no fix on the Go 1.26 line yet, so image scanners can still report it.

### Console 1.10.1 known limitations resolved in 1.11.0

- **Operational Settings on a node's Settings tab:** resolved by removal. The tile is gone, no WFA version applies operational settings, and the Console refuses a push.
- **Node Configuration on a node's Settings tab:** partly resolved. The form now sends only the fields you set (it no longer writes every field with the form's fixed values), so editing `node.json` as root is no longer needed to change one setting. It still cannot show a node's current values, and apart from Auto Update a change takes effect when the node's WFA service next restarts.
- **A push recorded as applied although automatic updates could not be set up:** 1.2.1 labelled it "Applied, with a warning"; it now reads "Saved on node; not configured on the host".

## Platform Release Context

WitFoo Console 1.11.0 is released together with [WitFoo Analytics 1.2.2](1.2.2.md) and [WitFoo Conductor 1.12.0](conductor-1.12.0.md).

## Component Versions

| Component | Version |
|-----------|---------|
| console-ui | 1.11.0 |
