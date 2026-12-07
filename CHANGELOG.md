# Changelog

All notable changes to Solera Linux are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to `YY.MM` versioning pinned to an
[Arch Linux Archive](https://archive.archlinux.org/) snapshot.

## [26.12.1] - 2026-12-07

Corrective rebuild of 26.12 on the same Arch Linux Archive snapshot.

### Fixed

- **SoleraGlass**: the `v1.1.0` top-bar backdrop blur added in 26.12 shipped
  too strong and conflicted with Blur my Shell's own panel blur. Tuned the
  blur down to a subtle level (`radius=4`, `brightness=0.98`) and disabled
  Blur my Shell's panel override by default, so SoleraGlass's own blur is
  what's visible.

## [26.12] - 2026-12-07

Tag: `v26.12`.

### Added

- **SoleraCapture**: native screenshot, annotation, OCR, scrolling-capture
  and screen-recording suite for GNOME Shell 51+, inspired by HyprCapture.
  Dual-process design (lightweight shell extension + on-demand GTK4/
  Libadwaita UI, 0 MB idle overhead) with CLI tools
  (`soleracapture-shot`/`-ocr`/`-record`). New package `soleracapture`
  (own repo: `calambrenet/soleracapture`), added to `solera-meta`.
- **SoleraGlass**: Solera's own GNOME Shell top-bar theme — transparent
  "Liquid Glass" panel and right-aligned clock, fully self-contained (no
  dependency on User Themes / Blur my Shell). First piece of Solera's own
  visual identity (icons and a GTK theme are planned on top of it). New
  package `gnome-shell-extension-solera-glass` (own repo:
  `calambrenet/gnome-shell-extension-solera-glass`), added to `solera-meta`.

## [26.11.2] - 2026-11-28

Corrective rebuild of 26.11 on the same Arch Linux Archive snapshot
(`2026/11/06`).

### Fixed

- `solera-update-extension-migration.service` no longer touches
  `enabled-extensions`/`disabled-extensions` on a fresh install. It ran
  `Before=gnome-session.target` and could be the first `gsettings` call of
  the session; if dconf/D-Bus wasn't fully up yet, the read of
  `enabled-extensions` came back empty instead of the `solera.d` system
  defaults, and the script wrote that empty-plus-`solera-update` list back as
  a permanent per-user override — silently disabling `dash-to-dock`,
  `blur-my-shell` and `compiz-alike-magic-lamp-effect` on first boot. The
  script now only reads/writes those keys when there is an actual stale
  per-user copy to migrate or `solera-update` was previously force-disabled;
  a plain first boot just writes the done-marker and exits.

## [26.11.1] - 2026-11-07

Corrective rebuild of 26.11 on the same Arch Linux Archive snapshot
(`2026/11/06`).

### Fixed

- Include the native GNOME Extensions application in the default installed
  system image.
- Put system executables ahead of Homebrew in the systemd user-service `PATH`
  while retaining Homebrew, so GNOME Tweaks resolves the system Python and
  PyGObject when launched from the desktop.
- Migrate existing users from an obsolete per-user Solera Update extension
  copy and stale disabled state. The migration keeps a backup, preserves other
  extension preferences, and runs only once so users can disable the indicator
  afterward.

## [26.11] - 2026-11-07

Monthly refresh: the image and the installer ISO rebuilt against a newer Arch
Linux Archive snapshot. `arkdep`, `solera-config`, `solera-meta`,
`solera-bootcheck` and `os-installer-config-solera` are unchanged since
`v26.09.3` — the only source changes are the four bundled GNOME Shell
extensions, forced by the GNOME major bump in the snapshot.

### Changed

- ALA snapshot bumped `2026/09/19` → `2026/11/06`. Of the 941 packages in the
  image, 922 come from the snapshot and **348 move forward** (the remaining 19
  are ours or AUR mirrors: `arkdep`, `solera-*`, `libnss-extrausers`, the four
  GNOME Shell extensions, `lib32-*`).
- **GNOME Shell extensions bumped for GNOME 51**: `dash-to-dock` 105 → 110,
  `blur-my-shell` 72 → 77, `compiz-alike-magic-lamp-effect` 24 → 25 and our own
  `solera-update` 0.1.2 → 0.1.3, whose `metadata.json` now lists `51` in
  `shell-version`. GNOME Shell refuses to load an extension whose metadata does
  not name the running shell version, so with the snapshot jump and without
  these bumps the image would have booted with no dock, no blur, no magic lamp
  and no update indicator. The three upstream bumps are GNOME 51 ready by
  upstream; `solera-update` is not, so `Main.panel.addToStatusArea()` and
  `Main.messageTray` deserve a look in Looking Glass on the first 26.11 boot.
- **GNOME 50.5 → 51.1**: `gnome-shell` 1:50.5 → 1:51.1, `mutter` 50.5 → 51.1,
  `gdm` 50.3 → 51.1.1, `nautilus` / `gnome-control-center` → 51.1,
  `libadwaita` 1.9.4 → 1.10.0, `gtk4` 4.22.5 → 4.24.1, `gjs` 1.88.1 → 1.90.1,
  `dconf` 0.49.0 → 51.0.
- **`systemd` 261.3 → 262.1** — first release built on the 262 series. Boot
  blessing (`solera-bootcheck` + `systemd-boot-check-no-failures`) and the
  preset policy applied on first boot are the two things to re-verify in the
  VM before promoting, following the D7 lesson from `26.09.2`.
- Kernel and firmware: `linux` 7.2.6.arch2 → 7.2.14.arch1, `linux-firmware`
  and `amd-ucode` 20260916 → 20261019, `intel-ucode` 20260812 → 20260925.
- Desktop stack and tooling: `mesa` 26.2.3 → 26.2.6, `pipewire` 1.6.8 →
  1.6.10 with `wireplumber` 0.5.17 → 0.5.18, `podman` 6.1.2 → 6.1.4, `flatpak`
  1.18.2 → 1.18.4, `openssh` 10.5p1 → 10.6p1, `git` 2.55.0 → 2.56.0,
  `github-cli` 2.101.0 → 2.103.3, `rclone` 1.75.1 → 1.75.2, `curl` 8.22.0 →
  8.23.0, `glibc` 2.44+r24 → 2.44+r50.

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.2.14.arch1 |
| GNOME (Shell / Mutter) | 51.1 |
| Mesa | 26.2.6 |
| systemd | 262.1 |
| glibc | 2.44 |
| NetworkManager | 1.58.1 |
| PipeWire / WirePlumber | 1.6.10 / 0.5.18 |
| Podman | 6.1.4 |
| Flatpak | 1.18.4 |
| GTK | 4.24.1 |
| rclone | 1.75.2 |
| github-cli | 2.103.3 |
| Dash to Dock | 110 |
| Blur my Shell | 77 |
| Compiz Magic Lamp | 25 |
| Solera Update | 0.1.3 |

## [26.09.2] - 2026-09-12

### Added

- **Automatic rollback for failed boots** via new package `solera-bootcheck`
  (26.09-1), now declared by `solera-meta` (26.04-20): two systemd units
  (`solera-bootcheck-graphical`, `solera-bootcheck-network`) plus the native
  `systemd-boot-check-no-failures.service`, all `RequiredBy=boot-complete.target`.
  A deployment must show a stable graphical session (GDM active and not
  crash-looping, no real login required), a responsive NetworkManager daemon
  (direct probe, no dependency on the masked `NetworkManager-wait-online`)
  and zero failed units before its entry is blessed; otherwise arkdep's
  native `+3` boot counter is consumed and after three consecutive failures
  systemd-boot silently falls back to the last known-good entry. A
  deterministic failure can be forced for validation via
  `solera.bootcheck=fail` on the kernel cmdline. Validated end-to-end in a
  VM: forced-fail cycle `+3`→`+0-3`→auto-revert, plus network and
  failed-unit injection, and recovery back to "good" on a clean boot.

### Changed

- `SOLERA_RELEASE` is now derived from the Arch Linux Archive snapshot
  (`SOLERA_ALA_DATE`) instead of a frozen `26.04`.
- `var.img` seeds an empty but valid `[solera]` repo database so the first
  `pacman -Syy` on a fresh deployment (including `arkdep layer`) doesn't
  fail on a missing `solera.db`.
- `gnome-shell-extension-solera-update` bumped to 0.1.2.

### Fixed

- `solera-config` (26.04-39), three latent bugs found while validating
  `solera-bootcheck`, each of which blocked boot blessing on every
  installed system:
  - Mask `systemd-networkd-wait-online.service`. systemd ≥256 applies the
    distro presets on first boot ("Applying preset policy"), and Arch's
    `90-systemd.preset` enables that unit alongside NetworkManager — it
    times out on every boot, leaving a `failed` unit that made
    `systemd-boot-check-no-failures` fail forever.
  - `user@.service` drop-in: add `TimeoutStopFailureStatus=success` so the
    15s stop cap killing a session that doesn't die cleanly (e.g. the
    `gnome-initial-setup` session on first boot) no longer leaves
    `user@<uid>` in `failed` state and penalizes the boot counter.
  - `solera-etc-bootstrap.service`: drop `After=local-fs.target`. It closed
    an ordering cycle with the fstab-generated `boot.automount`; systemd
    broke the cycle by non-deterministically deleting a job — when it was
    the automount, `/boot` (ESP) stayed unmounted all session and
    `systemd-bless-boot` failed with "Couldn't find $BOOT partition".
- `solera-config` (26.04-40): `solera-first-boot` now checks Flathub
  reachability **before** `flatpak remote-add` — with DNS not yet up the
  remote-add aborted the script (`set -e`), leaving the unit `failed`,
  which `solera-boot-check-no-failures` correctly counts as a bad boot,
  burning boot-counter tries on offline installs. The unit also drops its
  inert `After=/Wants=network-online.target` (both wait-online units are
  masked on purpose; the script's ping guard is the real gate). Found on
  first real deployment of `solera-bootcheck`.

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.2.4.arch1 |
| GNOME (Shell / Mutter) | 50.4 |
| Mesa | 26.2.2 |
| systemd | 261.3 |
| glibc | 2.44 |
| NetworkManager | 1.58.1 |

## [26.09.3] - 2026-09-19

### Fixed

- `arkdep` (2025.12.18-3): `migrate_files` now includes `etc/gshadow`
  alongside `etc/group`/`etc/passwd`/`etc/shadow`. Without it, any group
  membership added on the live system after install (e.g. `arkdep layer
  libvirt`, or any `usermod -aG`) migrates into `/etc/group` on every new
  deployment but not into `/etc/gshadow`, which stays whatever the image
  had at build time. `grpck` (run at boot via `shadow.service`) flags the
  mismatch and can't fix it non-interactively, so the service fails
  deterministically on every boot — which `systemd-boot-check-no-failures`
  treats as a bad boot regardless of how healthy the actual session is.
  Combined with `solera-bootcheck`, any deployment created after a
  post-install group change would never bless and would silently
  auto-revert after exactly 3 boots. Found on a real stuck deployment
  (`solera-26-09-build-20260912-143541`) that booted fine three times
  (10–70 min sessions each) yet kept being reported as "needs reboot" by
  the update indicator, right up to the point systemd-boot gave up on it.

### Package highlights

Tag: `v26.09.3`. ISO: `solera-2026.09.19-x86_64.iso` (~4.2GB).
Image: `solera-26-09-build-20260919-141157.tar.zst` (~2.1GB).

| Component | Version |
|---|---|
| Linux kernel | 7.2.6.arch2 |
| GNOME (Shell / Mutter) | 50.5 |
| Mesa | 26.2.3 |
| systemd | 261.3 |
| glibc | 2.44 |
| NetworkManager | 1.58.1 |

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.2.4.arch1 |
| GNOME (Shell / Mutter) | 50.4 |
| Mesa | 26.2.2 |
| systemd | 261.3 |
| glibc | 2.44 |
| NetworkManager | 1.58.1 |


## [26.09] — 2026-08-31

Security release. Tag: `v26.09`. ISO: `solera-2026.08.31-x86_64.iso` (~4.2 GB).
Image: `solera-26-04-build-20260831-085920.tar.zst` (~2.0 GB).

### Changed

- `[solera]` repo now requires `Required DatabaseOptional` in production
  `pacman.conf` instead of a bare `Required`; `image/build.sh` aborts the
  build if a production `pacman.conf` ever contains a real `TrustAll`
  directive.
- `solera-meta` drops `gnome-user-share`, whose hard dependency on `apache`
  was the only reason the `suexec` SUID binary entered the image
  (`solera-meta` 26.04-19).
- `solera-config` sets `LLMNR=no` in `systemd-resolved` (mDNS stays on by
  default — printer/Chromecast/AirPlay discovery) and ships a dedicated
  sysctl hardening drop-in: `kernel.kptr_restrict=2`,
  `kernel.dmesg_restrict=1`, `kernel.kexec_load_disabled=1`,
  `kernel.perf_event_paranoid=2`, `rp_filter=1`, ICMP redirects rejected
  (`solera-config` 26.04-38).
- `image/.../post_install.sh` now warns if the Solera signing key isn't
  populated in the image keyring, strips the SUID bit from `krb5`'s `ksu`
  (no Kerberos infra on a desktop install), and aborts the build if a
  `docker` group ever appears — Solera ships `podman-docker`'s CLI shim,
  never real Docker.
- Documented every hardening decision, including the still-open
  `x-scheme-handler` audit that needs a live build to finish, in
  `docs/security-hardening.md`.
- ALA snapshot bumped, pulling `linux` 7.1.9.arch1 → 7.1.11.arch1.

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.1.11.arch1 |
| GNOME (Shell / Mutter) | 50.4 |
| Mesa | 26.2.1 |
| systemd | 261.2 |
| glibc | 2.44 |
| NetworkManager | 1.58.1 |

## [26.08] — 2026-08-24

Maintenance release. Tag: `v26.08`. ISO: `solera-2026.08.24-x86_64.iso` (~4.2 GB).
Image: `solera-26-04-build-20260824-093721.tar.zst` (~2.0 GB).

### Changed

- `iso/pacman.conf` now renders from `iso/pacman.conf.template` at build time,
  anchored to the same Arch Linux Archive snapshot (`SOLERA_ALA_DATE`) as the
  system image — the live ISO's kernel now matches the installed image's
  kernel exactly, instead of tracking whatever Arch mirrors serve "today".
- `solera-welcome` now launches manually from the app menu instead of
  autostarting on first login; shebang pinned to `/usr/bin/python3` so it
  always uses Arch's interpreter, not a Homebrew/pyenv/conda one missing
  PyGObject (`solera-config` 26.04-37).
- Documented the release verification model: rewritten README/README.es,
  new `REPRODUCING.md`, published signing pubkey (`keys/solera-release.pub`).
- ALA snapshot bumped to `2026/08/23`, pulling `linux` 7.0.13.arch1 →
  7.1.9.arch1, `systemd` 261 → 261.2, GNOME 50.2 → 50.4, `mesa` → 26.2.1,
  `networkmanager` → 1.58.1.

### Fixed

- zsh command history now persists across reboots — `/etc/skel/.zshrc` was
  missing `HISTFILE`/`SAVEHIST`, so history was lost on every login.

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.1.9.arch1 |
| GNOME (Shell / Mutter) | 50.4 |
| Mesa | 26.2.1 |
| systemd | 261.2 |
| glibc | 2.44 |
| NetworkManager | 1.58.1 |

## [26.06.3] — 2026-06-26

Feature release. Tag: `v26.06.3`. ISO: `solera-2026.06.26-x86_64.iso` (~4.1 GB).
Image: `solera-26-04-build-20260626-152035.tar.zst` (~2.0 GB).

### Added

- Plymouth boot splash branded with the Solera logo. `solera-config` now ships a
  custom `solera` Plymouth theme — a clone of Arch's `spinner` with the Solera sun
  logo as the watermark, rasterized from the same `solera-logo.svg` used by GDM —
  sets `Theme=solera` in `plymouthd.conf`, and runs `plymouth-set-default-theme
  solera` before dracut packages the initramfs. The installer now writes
  `rw quiet splash` on the kernel command line so Plymouth starts in graphical
  mode. Boot and login logos now match. (New installations only; already-installed
  systems need a one-line template patch — see `docs/STATUS.md`.)
- `gnome-shell-extension-solera-update` v0.1.1 — gates the first update check on
  network connectivity, avoiding a spurious "no updates" notification on first
  boot before the network is up.

### Changed

- ALA snapshot bumped forward, pulling `linux` 7.0.12.arch1 → 7.0.13.arch1 and
  `systemd` 260.2 → 261, plus minor upstream refreshes.
- `solera-config` 26.04-36 (Plymouth theme), `solera-meta` 26.04-18.

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.0.13.arch1 |
| GNOME (Shell / Mutter) | 50.2 |
| Mesa | 26.1.3 |
| systemd | 261 |
| glibc | 2.43 |
| NetworkManager | 1.56.1 |
| PipeWire / WirePlumber | 1.6.7 / 0.5.15 |
| Podman | 5.8.3 |
| Flatpak | 1.18.0 |
| GTK | 4.22.4 |
| rclone | 1.74.3 |
| github-cli | 2.95.0 |
| Solera Update extension | 0.1.1 |

935 packages in the image.

## [26.06.2] — 2026-06-23

Feature release. Tag: `v26.06.2`. ISO: `solera-2026.06.23-x86_64.iso` (~4.1 GB).
Image: `solera-26-04-build-20260623-153431.tar.zst` (~2.0 GB).

### Added

- `gnome-shell-extension-solera-update` (v0.1.0) — top-bar indicator that checks
  for new Solera images via `arkdep`, notifies the user, launches the deployment
  through a `pkexec` polkit dialog, animates the icon while deploying, and offers
  to reboot when finished. Installed system-wide and enabled by default via a
  `solera-config` dconf override (`enabled-extensions`).
- `gnome-shell-extension-solera-update` added to the build package list of
  `scripts/ci-build.sh` (and `rebuild-solera.sh`) so the containerized build
  pipeline produces and publishes it to the localrepo.

### Changed

- ALA snapshot bumped from `2026/06/15` to `2026/06/22`, pulling in minor
  upstream package refreshes (Mesa, PipeWire, WirePlumber, …).

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.0.12.arch1 |
| GNOME (Shell / Mutter) | 50.2 |
| Mesa | 26.1.3 |
| systemd | 260.2 |
| glibc | 2.43 |
| NetworkManager | 1.56.1 |
| PipeWire / WirePlumber | 1.6.7 / 0.5.15 |
| Podman | 5.8.3 |
| Flatpak | 1.18.0 |
| GTK | 4.22.4 |
| rclone | 1.74.3 |
| github-cli | 2.95.0 |
| Solera Update extension | 0.1.0 |

935 packages in the image.

## [26.06.1] — 2026-06-20

Maintenance release. Tag: `v26.06.1`. ISO: `solera-2026.06.20-x86_64.iso` (~4.1 GB).
Image: `solera-26-04-build-20260620-075443.tar.zst` (~2.0 GB).

### Added

- `rclone` — cloud storage sync, added to the default package set (`solera-meta`).
- `github-cli` (`gh`) — official GitHub CLI, added to the default package set.
- Containerized build pipeline (`build/Containerfile`, `scripts/ci-build.sh`,
  `build/run-build-test.sh`, `build/run-full-build.sh`): builds packages, image
  and ISO in a privileged podman container, since the host now runs Solera
  (immutable, read-only) and can no longer host the build toolchain. Supersedes
  host-based `rebuild-solera.sh`.
- `build/test-iso-qemu.sh` — headless QEMU/UEFI boot-test harness for the ISO.

### Fixed

- Container build copies only git-tracked files (avoids permission errors from
  root-owned scratch left by previous builds) and exposes the host `/dev` so the
  loop mounts of `arkdep-build`/`mkarchiso` work under `--privileged`.

### Package highlights

| Component | Version |
|---|---|
| Linux kernel | 7.0.12.arch1 |
| GNOME (Shell / Mutter) | 50.2 |
| Mesa | 26.1.2 |
| systemd | 260.2 |
| glibc | 2.43 |
| NetworkManager | 1.56.1 |
| PipeWire / WirePlumber | 1.6.6 / 0.5.14 |
| Podman | 5.8.3 |
| Flatpak | 1.18.0 |
| GTK | 4.22.4 |
| rclone | 1.74.3 |
| github-cli | 2.95.0 |

934 packages in the image.

## [26.06] — 2026-06-16

Second alpha. Tag: `v26.06`. ISO: `solera-2026.06.16-x86_64.iso` (~4.0 GB).
Image: `solera-26-04-build-20260616-211400.tar.zst` (~2.0 GB).

### Added

- Screenfetch with the Solera sun logo and branded distro name.
- `CODEOWNERS` so PRs auto-request review from the maintainer.
- `AUTHORS` file and maintainer section in README.
- Open-source community files (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `LICENSE`).
- `solera` CLI wrapper over `arkdep` (`solera update`, `solera layer`, `solera list`).
- Mandatory GPG signature check on `solera update` via `arkdep` defaults.
- `os-installer-config-solera`: deploy bundle from ISO cache, seed `trusted-keys` for signature verification, persist `/arkdep/config` with `gpg_signature_check=2`.
- `packages/gnome-shell-extension-blur-my-shell` (v72).
- `packages/gnome-shell-extension-compiz-alike-magic-lamp-effect` (v24).
- `packages/gnome-shell-extension-dash-to-dock` (v105).
- `packages/libnss-extrausers` (v0.6) — system user database merged into `/usr/lib`.
- `packages/zsh-theme-powerlevel10k` (v1.20.0) — with pre-built `gitstatusd` binary.
- `gamemode` and `lib32-gamemode` for gaming support.
- `solera-meta`: full GNOME desktop, PipeWire audio stack, Flatpak/Flathub, Podman/Distrobox/Homebrew, zsh+p10k, programming fonts, enterprise packages (SSSD, Samba, CUPS, WireGuard).
- `solera-config`: dconf overrides (keyboard, dash-to-dock, shell, background, color-scheme, WM, console, blur-my-shell), GDM greeter branding, `/etc/skel` (`.bashrc`, `.zshrc`, `.p10k.zsh`), `solera-first-boot` (Flatpak preinstall), zram swap service, `solera-welcome` GTK4 app, factory pattern for `/etc` overrides, sysctl tweaks, systemd timeout reduction, `ufw` enabled by default, `NetworkManager-wait-online` masked, `malcontent-timer` masked.
- `solera-keyring` with real GPG signing key (RSA 4096-bit, `release@soleralinux.org`).
- `image/arkdep-build.d/solera/`: reproducible image recipe pinned to Arch Linux Archive via `pacman.conf.template`, dracut with plymouth integration, `systemd-sysusers` for gdm user, `nsswitch.conf` with `extrausers`.
- `iso/`: archiso profile with systemd-boot (UEFI-only), GNOME live session, `os-installer` integration, branded boot entries.
- `scripts/build-iso-local.sh`: end-to-end local ISO build.
- `scripts-privados/publish-repo.sh`, `publish-image.sh`, `publish-finalize.sh`: manual publish pipeline to Cloudflare R2.
- Documentation: `solera-diseno-tecnico.md`, `docs-privados/STATUS.md`, `docs-privados/INFRA.md`, `docs-privados/ciclo-desarrollo-release.md`, `docs-privados/inventario-maquina.md`.

### Changed

- `arkdep` defaults patched to point at `repo.soleralinux.org/stable/images` with `gpg_signature_check=2`.
- `os-installer-config-solera` fstab uses `x-systemd.automount` for ESP.
- `solera-meta` now excludes `gnome-tour` from the default install.

### Fixed

- ESP mounted via automount so `solera update` can write kernel images without blocking boot.
- GPG signature check relaxed to `0` during initial cache deploy from ISO (trusted medium), restored to `2` for updates over the network.

## [26.04] — 2026-06-07

Initial public alpha. Tag: `v0.1.0-alpha`. First commit with project skeleton.

### Added

- Project skeleton: `packages/`, `image/`, `iso/`, `solera-diseno-tecnico.md`.
- `packages/solera-meta`: meta-package declaring all Solera dependencies.
- `packages/solera-config`: branding, dconf defaults, systemd units.
- `packages/solera-keyring`: PGP keyring for Solera's pacman repository.
- `packages/arkdep`: mirror of upstream Arkane Linux toolkit.
- `packages/os-installer`: mirror of upstream p3732/os-installer.
- `packages/os-installer-config-solera`: installer scripts for Solera deployment.
- `image/arkdep-build.d/solera/`: arkdep image recipe.
- `iso/`: archiso installer profile.
- `.github/workflows/build.yml`: CI/CD pipeline skeleton (S3+CloudFront, not yet active).
- `solera-diseno-tecnico.md`: authoritative technical design document.
- `docs-privados/inventario-maquina.md`: package inventory from the developer's machine.

[Unreleased]: https://github.com/calambrenet/solera/compare/v26.11.2...HEAD
[26.11.2]: https://github.com/calambrenet/solera/compare/v26.11.1...v26.11.2
[26.11.1]: https://github.com/calambrenet/solera/compare/v26.11...v26.11.1
[26.11]: https://github.com/calambrenet/solera/compare/v26.09.3...v26.11
[26.09]: https://github.com/calambrenet/solera/compare/v26.08...v26.09
[26.06.1]: https://github.com/calambrenet/solera/compare/v26.06...v26.06.1
[26.06]: https://github.com/calambrenet/solera/compare/v0.1.0-alpha...v26.06
[26.04]: https://github.com/calambrenet/solera/releases/tag/v0.1.0-alpha
