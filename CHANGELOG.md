# Changelog

All notable changes to `vpasskey-btw` are recorded here. This project follows
[semantic versioning](https://semver.org/) for the wrapper; the upstream
authenticator has its own version.

The tested browser and site status is not repeated here. See
[docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) for the current matrix and the
[open issues](https://github.com/brrrassica/vpasskey-btw/issues) for planned
work.

## [Unreleased]

### Fixed

- `install.sh`'s post-install ownership checks now use `stat -L` to follow
  symlinks the same way as the `[[ -f ]]` guards, so they validate the
  installed target file and the `install-state` stamp rather than the link
  itself (#60, #67).
- `scripts/check-install-targets.sh` now follows symlinks with `stat -L` in
  snapshot/compare and check modes, so shared-directory snapshots and trust
  checks describe the target directory rather than the link inode (#61, #66).
- `uninstall.sh --dry-run` now prints the complete removal set, including
  `/usr/share/doc/passkey-tpm` and `/usr/share/licenses/passkey-tpm`. The
  preview and the real removal share one set of arrays, so they cannot drift
  apart again (#46).
- `install.sh` now applies and verifies the ACL contract on the parent
  directories it creates for missing non-`/usr` destinations, not just on the
  staged files and project trees (#44).
- `install.sh` now verifies the `install-state` stamp it writes after the
  contract block: the file must exist, be `root:root`-owned, and carry no named
  ACL entry (#45).

## [0.1.8] — 2026-12-09

### Changed

- The passkey-tpm pin moves to `brrrassica/passkey-tpm` tag `v0.1.0-brrr4`
  (commit `4925c37`), two patch tags past the released `brrr2`. `brrr4`
  carries the Firefox `allowList`/stale-prompt fix, TPM recovery after a
  cleared or replaced TPM, the single-instance tray fix, the zbus 6 migration,
  canonical wire-format key comparison, short handle IDs for discoverable
  credentials, verified handle-ID selection, `PinRetries`-typed PIN retry
  accounting, and clickable presence prompts that close when stale. The
  documentation describes the fork as this project's intentionally separate
  upstream.
- Adopted `brrr4`'s fail-closed handling of an empty `allowList`: it no longer
  falls through to discoverable credentials. WebAuthn clients omit the list
  for discoverable flows, so an empty one is treated as a malformed request.
  The 0005 patch marker now tracks the resident/discoverable lookup instead of
  the removed fallback comment.

## [0.1.7] — 2026-11-22

### Changed

- Moved the authenticator pin back to the `brrrassica/passkey-tpm` QA fork as
  `v0.1.0-brrr2` (`d8acb31`), based on `fork/main` instead of the old
  `v0.1.0-brrr1` release. The upstream `dangerousplay` beta.3 pin is no longer
  used; the zbus 6/release-tooling commits were deliberately not taken.
- Cherry-picked upstream `d748694` onto the fork so Firefox sign-in with an
  allowList works and stale fingerprint banners are closed. The fork's prompt
  backends and retries were kept, the tests were adapted to `Command` and
  `Presence`, and empty allowLists remain discoverable. Tokenless silent probes
  now return `NO_CREDENTIALS`, matching upstream's fail-closed semantics.
- All seven patch markers are present in the fork tag, so the default install
  skips the archived patch series.

### Fixed

- Restored the installer's "already installed" fast path. It had been
  unreachable because a numeric flag was tested as a string and the pre-sync
  stamp had an empty resolved commit; it now also requires the wrapper's own
  `/usr/bin/passkey-tpm` and stamp before skipping a rebuild.
- Rejected untracked files in the nested checkout, dropped the install stamp
  before build/staging, and used `cargo build --release --locked` so a stale
  lockfile cannot dirty the tree or change dependency resolution.
- Checked every ancestor directory before installing into it and before
  creating missing parents, so an untrusted `/etc/xdg`-style chain can no
  longer be adopted. ACL verification now also catches default ACL entries.
- Made `uhid`, udev trigger, and D-Bus reload failures non-fatal warnings; made
  `--purge` report user/group deletion failures unless `--force` is used.
- Corrected `uninstall.sh --dry-run --force`, stale documentation links, the
  capture-script protocol path/casing, omitted hostnames from capture records,
  and the `verify.sh --bio` guard against a checkout/installed-version mismatch.
- Added `scripts/check-repo.sh` and a CI workflow for shell syntax, ShellCheck,
  offline CLI smoke tests, Markdown links, and pin/docs consistency.

## [0.1.6] — 2026-11-05

Patch release on top of 0.1.5-fix, carrying the develop fixes into the release
line.

### Fixed

- `install.sh` records `/usr/lib/passkey-tpm/install-state` only after the ACL
  verification and the user-service setup have succeeded, and drops an old stamp
  before changing the installed tree. A failed install can no longer make the
  retry fast path report "already installed" and skip the step that failed
  ([#10](https://github.com/brrrassica/vpasskey-btw/issues/10)).
- `verify.sh` guards the optional `fido2-token` probe, so a machine without
  libfido2 reports the missing tool instead of aborting the whole preflight with
  status 127 ([#11](https://github.com/brrrassica/vpasskey-btw/issues/11)).
- `scripts/passkey-doctor.sh --output` propagates `tee` failures and exits
  non-zero when the redacted report cannot be written
  ([#12](https://github.com/brrrassica/vpasskey-btw/issues/12)).

## [0.1.5-fix] — 2026-11-04

Installer reliability follow-up to 0.1.5.

### Fixed

- `install.sh` no longer breaks on a pre-existing install that an earlier
  privileged run left with root-owned `passkey-tpm/target/dist` (or `.git`)
  files. The generated trees are reclaimed before building and staging.
- Running the installer with `sudo` now re-executes it as the invoking user
  instead of failing at `systemctl --user`, which has no session bus for root.
  A bare root invocation without `SUDO_USER` fails with a clear message.
- The final `passkey-tpm info` summary suppresses the expected libtss2
  `/dev/tpmrm0: Permission denied` stderr noise, so a successful install no
  longer looks like a failure. The device state is still reported.

## [0.1.5] — 2026-11-04

A halfway release between 0.1.0 and 0.2.0, carrying the installer reliability
fixes and the tray lifecycle fixes.

### Added

- A prompt backend abstraction in the agent with
  `PASSKEY_PROMPT=auto|native|polkit|notification|terminal`.
  `auto` prefers the polkit desktop dialog, then a critical notification, then a
  terminal prompt. The native full-screen overlay is detected but not built yet;
  requesting it falls back to the next available backend instead of failing the
  passkey operation.
- A polkit-driven fingerprint prompt. When the installed
  `io.github.dangerousplay.PasskeyTpm1` action and a `pam_fprintd.so` line in
  `/etc/pam.d/polkit-1` are present, the broker calls `CheckAuthorization` and
  Omarchy shows the same fingerprint card as `sudo`. The broker still makes the
  verification decision and the direct `fprintd` path remains the fallback.
- A retry loop around fingerprint verification: up to 3 attempts per request,
  500 ms apart, with cancellation honoured between and during attempts.
- `PASSKEY_UV_TIMEOUT_SECS` to configure the user-verification deadline
  (default 60 s). The agent's broker timeout now tracks it with 15 s of
  headroom.
- `./verify.sh --prompt` to report the selected prompt backend and session
  detection, and `./verify.sh --compat` to locate the local WebAuthn
  compatibility page.
- `scripts/passkey-doctor.sh` for redacted diagnostics, including an optional
  live journal trace of the agent and broker.
- `scripts/capture-webauthn-site.sh` plus `plans/compat/` for recording a
  reproducible, redacted site capture.
- `browser-test-compat.html`, a localhost matrix for attachment mode, resident
  keys, user verification, allow/exclude lists, `credProtect`, cancellation,
  concurrent requests, and retry after a mismatch.
- `scripts/check-install-targets.sh` to refuse an install into a directory that
  is not `root:root`, and to verify the installer did not change directory
  ownership or modes.
- `install.sh --dry-run`, `--force`, `--version`, and `--help`; matching
  `--dry-run`, `--force`, `--version`, and `--help` in `uninstall.sh`.

### Changed

- The upstream pin is now `passkey-tpm v0.1.0-brrr1` (commit `dc4fda7`) from
  [`brrrassica/passkey-tpm`](https://github.com/brrrassica/passkey-tpm), read
  from `versions.env`. An existing `passkey-tpm/` checkout is fetched and
  detached to the pinned commit instead of being reused blindly, and the fetched
  ref must resolve to the pinned SHA unless a development ref is overridden.
- Local fixes are carried as a tracked patch series in `patches/`. The fork
  release `v0.1.0-brrr1` already contains patches 0001–0003, so `install.sh`
  checks a marker per patch and skips only those already in the tree. An older
  pristine pin still gets the whole series, and the patches newer than the pin
  (currently 0004 and 0005) are applied on top.
- The installer installs each staged file with explicit `root:root` ownership
  and modes instead of copying a staging tree, which previously could stamp the
  invoking user's ownership onto shared system directories.
- `getInfo` now derives `firmwareVersion` from the crate version, advertises
  `uvModality` (fingerprint), and aliases the enforced message and credential-ID
  limits instead of duplicating literals.
- Documentation now covers the prompt backends, installer safety checks,
  diagnostics, trace collection, and the tested compatibility matrix.

### Fixed

- A single `verify-no-match` no longer ends a WebAuthn request immediately.
- An empty `allowCredentials` list is treated as "no restriction", so a
 discoverable assertion can complete instead of returning
 `CTAP2_ERR_NO_CREDENTIALS`. Resident-key metadata, multi-credential ordering,
 exclusion, and the 64-credential limit are now covered by regression tests.
- A 30 s verification deadline no longer cuts off a browser or user that needs
  more time.
- The installer no longer skips a stale `passkey-tpm/` checkout, so a fresh
  install and an upgrade install both build the pinned commit.
- The installer's already-installed fast path reads the version field correctly
  and compares the recorded pin and local patch series, so a new patch is no
  longer skipped while the upstream tag stays the same.
- The installer selects the staging tree from the version it just built instead
  of the lexicographically last `target/dist` directory, so a downgrade or ref
  override no longer installs a stale release.
- The tray is now managed as part of the package: `install.sh` installs the
  staged `/etc/xdg/autostart/passkey-tpm-tray.desktop` as `root:root`, and
  `uninstall.sh` removes both `/usr/bin/passkey-tpm-tray` and that autostart
  entry. Previously the uninstaller left the tray binary behind and the
  installer never copied the autostart file.
- `enforceCredentialProtectionPolicy` is validated instead of silently ignored;
  a `true` flag without a `credProtect` policy now returns
  `CTAP2_ERR_INVALID_OPTION`.

### Upgrade notes

- Existing passkeys created under `v0.1.0-beta.1` remain valid. The credential
  store format did not change between the two upstream tags.
- If a site rejects a passkey that used to work, treat it as a stale
  credential: delete the passkey on the site, then register again. Deleting the
  platform-side passkey does not wipe the local key store.
- Re-run `./install.sh` to pick up the new pin, patches, and prompt behavior.
  `./install.sh --force` is available for a reinstall; a dirty `passkey-tpm/`
  checkout remains a hard error.

### Known limitations

- The native Omarchy layer-shell overlay is not implemented yet. On a graphical
  session the polkit dialog is the primary prompt, with a notification fallback.
- Linux browsers still report "partial passkey support" because the device is a
  virtual cross-platform security key, not a platform authenticator.
- Snap and Flatpak browsers cannot see the virtual key.
- The upstream authenticator is pre-alpha and has not had a security review.
