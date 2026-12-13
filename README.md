# Pocket Tank for Raspberry Pi

This repository serves the signed stable update feed for the 800×480 ARM64 build on Raspberry Pi OS Trixie. The updater reads [the stable channel](pocket-tank/channels/stable.json) over HTTPS, checks its referenced manifest against the existing Ed25519 public key and verifies package size and SHA-256 before staging.

For M12-R1, run the publisher Mac’s companion repair once to update the installed supervisor and daily checker. Finish earlier transfers before upgrading. Use matching M12-R1 versions for Tank Link.

On a migrated tank, open **Settings → Updates** to check, download and apply. The supervisor checks the new runtime and retains the previous version with its matching save for rollback.

Software versions are immutable. Periodic signed date renewals keep the same package, sequence and release ID. The original manifest inside a release directory can expire. Follow the stable channel for the current signed dates.

See [third-party notices](THIRD_PARTY.md) and [licence](LICENSE). The package includes the applicable notices and PolyForm Noncommercial licence for the backdrop themes.
