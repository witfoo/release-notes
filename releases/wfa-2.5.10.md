# WitFoo Agent (WFA) v2.5.10

**Released:** 2026-12-03

## What changed

- `wfa` started as a user other than root whose sudo allows commands without a password (the default on Ubuntu cloud images, including the WitFoo AWS image) now runs itself again through sudo without asking for a password, so `wfa configure` goes straight to the wizard. In 2.5.9 it stopped at the sudo password prompt there. wfa first checks, without a terminal, whether sudo allows wfa, or any command, for the user without a password, so a user with a `NOPASSWD` rule for `/usr/bin/wfa` only is not asked either; when it does not, sudo asks for the password as before. A user whose sudo always needs a password is asked for it, and a user who may not use sudo still gets `wfa configure must run as root: run sudo wfa configure`. For a user whose sudo needs a password, each such run now leaves two `a password is required` lines in the sudo log before the password is asked (the checks); a rule that counts sudo authentication failures counts them.

## Install or upgrade

The packages are in the WitFoo apt and rpm repositories. An appliance with automatic updates enabled (`auto_update: true`) receives this release at its next update check.
