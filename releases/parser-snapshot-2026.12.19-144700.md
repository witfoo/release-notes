# WitFoo Parsers v2026.12.19-144700

**Release Date:** 2026-12-19

## Summary

Release v2026.12.19-144700 of WitFoo Parsers.

## Changes

- 07aa3d1b74 test(signal-parser): pin Windows DNS address fallback and ids 262/279/280; say the roles are unverified
- 38a1898604 docs(cloudflare): the Logpush field names ship from 1.2.2, not 1.2.1
- ca04a5871e fix(signal-parser): give Windows DNS recursion and zone-transfer events the right client and server
- 8b3312d161 feat(msgraph): Entra users pull carries the fields Google SecOps' AZURE_AD_CONTEXT parser maps
- 271291a219 chore(supply-chain): pin golang.org/x/{net,crypto,sys,term,text,tools,mod,sync} v0.64.0/v0.60.0/... in go.work, every go.mod/go.sum and root vendor/
- de6a8fc557 feat(secops): Darktrace, Windows DNS, Tenable vulnerabilities and Cloud Security, Cloudflare audit/firewall split
- bd442819b5 chore(vendor): pin the re-forked modules in go.work, every go.mod and go.sum, and regenerate root vendor/ (1.2.1-secops)
- 74e79a5cd8 fix(parsers): only Identity Protection records get microsoft_entra_id_protection (D4)
- 91f9542922 fix(parsers): Entra ID users and devices inventory gets its own stream, microsoft_entra_inventory
- c952cf9802 fix(parsers): Entra ID Protection gets its own stream, microsoft_entra_id_protection
- 34d03b8637 fix(parsers): keep the original log in the artifact message

## Quality Assurance

### Test Results

- **System Tests:** Unknown
- **E2E Tests:** Unknown

---
*Release notes generated without AI assistance (API unavailable)*
*Repository: witfoo-dev/analytics*