# Credits and attributions

`vpasskey-btw` is a thin, friendly wrapper: an installer, documentation, and a
test harness. The hard part — the actual FIDO2/WebAuthn authenticator — is other
people's excellent work. Please support and star the upstream projects.

## The authenticator

**[passkey-tpm](https://github.com/brrrassica/passkey-tpm)** — this project's
upstream is the `brrrassica` fork, an *intentionally separate* continuation of
the original **[dangerousplay/passkey-tpm](https://github.com/dangerousplay/passkey-tpm)**
by **Davi Henrique ([@dangerousplay](https://github.com/dangerousplay))**.

- License: MIT OR Apache-2.0
- The original author implemented the TPM-backed virtual security key, the
  broker/agent split, the CTAP2 logic, the fprintd user verification, and the
  packaging files. The fork keeps those on a deliberately lighter stack, adds
  its own features (configurable prompt backends, UV timeouts), and
  cherry-picks worthwhile upstream bugfixes without absorbing the rest.
- This project pins it through `versions.env`, currently the
  [`brrrassica/passkey-tpm`](https://github.com/brrrassica/passkey-tpm) tag
  `v0.1.0-brrr4` (`4925c37`). That tag carries the local patch series and
  cherry-picks of upstream fixes (Firefox `allowList`/stale prompts, TPM
  recovery after a cleared or replaced TPM, single-instance tray, zbus 6,
  handle-ID and PIN-retry fixes).

Report bugs in the pinned fork against
[`brrrassica/passkey-tpm`](https://github.com/brrrassica/passkey-tpm/issues);
report problems that also reproduce with the original
[`dangerousplay` project](https://github.com/dangerousplay/passkey-tpm/issues)
there.

## Local patches

These changes are carried by the pinned fork tag. The patch files remain here
as the reference series; `install.sh` checks their markers and skips them
because the pin already contains them:

| Patch | Purpose |
|---|---|
| [`0001`](../patches/0001-0.2.0-retries-timeouts-prompt-foundation.patch) | fingerprint retry loop, configurable UV timeout, broker-timeout alignment, and the agent prompt backend selector |
| [`0002`](../patches/0002-0.2.0-getinfo-advertisement-audit.patch) | `getInfo` advertisement audit: derived `firmwareVersion`, `uvModality`, enforced limit aliases, and a regression test |
| [`0003`](../patches/0003-0.2.0-polkit-fingerprint-prompt.patch) | polkit fingerprint prompt driven by the broker, with direct `fprintd` as the fallback |
| [`0004`](../patches/0004-0.2.0-credprotect-enforcement.patch) | `credProtect` policy enforcement and matching regression coverage |
| [`0005`](../patches/0005-0.2.0-resident-key-coverage.patch) | resident-key metadata coverage and empty-`allowList` discoverability |
| [`0006`](../patches/0006-0.2.0-hmac-secret-coverage.patch) | end-to-end `hmac-secret` extension coverage |
| [`0007`](../patches/0007-0.2.0-uv-pin-status-coverage.patch) | UV/PIN capability and status-code coverage |

The wrapper's installer, scripts, test pages, and documentation are original to
this project. All seven patches remain under the upstream MIT OR Apache-2.0
terms because they modify upstream code.

## Lineage of the idea

The "virtual FIDO2 key over `/dev/uhid`" approach comes from:

- **[psanford/tpm-fido](https://github.com/psanford/tpm-fido)** by Peter
  Sanford — the original TPM-backed FIDO token for Linux.
- **[mc256/tpm-fido2-thinkpad-linux](https://github.com/mc256/tpm-fido2-thinkpad-linux)**
  by mc256 — the ThinkPad-focused fingerprint/TPM variant that inspired the
  fingerprint user-verification flow.

Related prior art worth knowing:

- [xe-nvdk/llavero](https://github.com/xe-nvdk/llavero)
- [myrtree/cv2-fido](https://github.com/myrtree/cv2-fido)
- [cowboyrushforth/verifidod](https://github.com/cowboyrushforth/verifidod)

## System components used

| Component | Role | License |
|---|---|---|
| [fprintd](https://gitlab.freedesktop.org/libfprint/fprintd) / [libfprint](https://gitlab.freedesktop.org/libfprint/libfprint) | fingerprint verification | LGPL-2.1+ |
| [tpm2-tss](https://github.com/tpm2-software/tpm2-tss) | TPM 2.0 access | BSD-2-Clause |
| [systemd](https://systemd.io/) | services, sessions, sysusers | LGPL-2.1+ |
| [polkit](https://gitlab.freedesktop.org/polkit/polkit) | authorising fprintd for the broker and rendering the desktop fingerprint prompt | LGPL-2.0+ |
| [libfido2](https://github.com/Yubico/libfido2) | diagnostic tools (`fido2-token`) | BSD-2-Clause |

## This project

Installer, scripts, test page, and documentation: **MIT © 2026 Sam Ralial**.

See [LICENSE](https://github.com/brrrassica/vpasskey-btw/blob/main/LICENSE).

## Trademarks

YubiKey, Windows Hello, Touch ID, Chrome, Chromium, Brave, Firefox and other
names are trademarks of their respective owners and are used here only to
describe interoperability.