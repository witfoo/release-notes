# WitFoo Agent (WFA) v2.5.11

**Released:** 2026-12-05

## What changed

- A Reporter Lite or Reporter Pro product chosen in `wfa configure` now offers the Analytics AIO + Conductor and Analytics AIO roles, so the wizard can be finished on a Reporter product and a Reporter trial license can be requested. In 2.5.10 and earlier the role menu was empty for Reporter and every role number was refused, so the wizard could not go past the role step.
- The trial End User License Agreement that `wfa configure` shows before it requests a trial license states the 15-day term of the trial license and is accepted by typing yes at the prompt. A bare y at that prompt is asked again.

## Install or upgrade

The packages are in the WitFoo apt and rpm repositories. An appliance with automatic updates enabled (`auto_update: true`) receives this release at its next update check.
