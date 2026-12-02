# WitFoo Parsers v2026.12.02-215556

**Release Date:** 2026-12-02

## Summary

Release v2026.12.02-215556 of WitFoo Parsers.

## Changes

- b98fe3d334 test(parsers): the source guard reads every file of the package and folds constant strings; a whitespace-only body is pinned (#1779 review)
- c69a474887 fix(parsers): plugin-skip and empty lines are management records; pin the two allowed types and the exact app name (#1779 review)
- 81559e14d4 feat(parsers): vmwareesxisnutil - VMware ESXi DPU utility library (snutil_pylib) logs
- df18491479 feat(parsers): vmwarensxdavim - VMware NSX ops agent nsxdavim component logs from ESXi hosts
- 6c805fbc40 chore(vendor): pin the re-forked modules in go.work, every go.mod and go.sum, and regenerate root vendor/ (1.2.1)
- 0253bb8e85 chore(vendor): pin the re-forked modules in go.work, every go.mod and go.sum, and regenerate root vendor/ (1.2.1)
- b5631bff39 docs: build and run instructions name the package, not cmd/main.go
- 3dca713411 fix(harness, guards): every first-party go build/install/run names a package, never a .go file
- ae7b4b88b5 test(signal-parser): the broker-restart tests wait for all three pipelines to be stopped and in Run again before asking whether artifacts flow (#1521)
- 0db2500c88 fix(signal-parser): a pipeline's Stop no longer closes the broadcast hubs the registry owns, so the pipelines carry data again after a broker outage (#1521)
- c195ed86ea port(conductor): the flow contract states where the attribution keys land, and the pipeline is measured to match (#829)
- 3687e6992f port(utils): the integrations catalog generator (issue #531) and its generated catalog
- 66d5a6d5cc port(conductor): flow and NPM ingest bundle, 3 of 3 - the hand merges that adapt the port to the line, and what had to wait for them
- 632d9e6888 port(conductor): flow and NPM ingest bundle, 2 of 3 - the 25 shared files, carrying only the bundle's own hunks
- 19feaa4d1a port(conductor): flow and NPM ingest bundle, 1 of 3 - the 377 files only the bundle changed, as origin/staging has them
- f0d599ad60 security fix: stale password consumers
- 0419f81194 security fix: loopback places beyond cap
- 6931bbbbf7 security fix: the connection-limit documents state the caps the budget gives and the helpers add no analysis finding
- e839ee63d5 security fix: parser debug body comment
- 799356bb5f security fix: debug listener bounds
- 35c87f9734 security fix: sweep gap tests
- 61e2ba0f61 security fix: metrics listener limits
- f9dceedc4c security fix: responder request bounds
- 7e7f834c84 security fix: parser debug bounds
- 0e32ac6c39 security fix: parser debug bounds
- 55932b5f02 fix(conductor-ui): the TCP/7514 help text names the framing the listener reads (octet counting), and the architecture tables stop calling 7514 a custom protocol
- 9b14d17dd6 test(parsers): the Arista fixtures of 17 September carry synthetic device addresses (aristawipssensor_parser_test.go: 3 values, 6 occurrences on 5 lines)
- 482202bff8 security fix (PF-121)
- 8437ceb1d4 security fix (PF-121)

## Quality Assurance

### Test Results

- **System Tests:** Unknown
- **E2E Tests:** Unknown

---
*Release notes generated without AI assistance (API unavailable)*
*Repository: witfoo-dev/analytics*