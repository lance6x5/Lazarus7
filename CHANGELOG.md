# Changelog

All notable changes to Lazarus7. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/).
The release workflow publishes the matching section below as each GitHub release's notes, and the
[website](https://lance6x5.github.io/Lazarus7/#changelog) shows it too.

## [1.9.1] - 2026-12-12

### Changed
- The website opens in the new service-manual design for first-time visitors. If you picked Classic, it stays your choice, and the Design switch is still at the top.

## [1.9.0] - 2026-12-11

### Added
- **The original design is back as the default; the new design is one tap away under Design: New.** A
  "Design: Classic | New" switch sits at the top of both versions of the website. Your choice is remembered on this
  device and takes effect straight away; first-time visitors see the Classic design. Switching doesn't add an extra
  step to the Back button, and the "Before you begin" ticks you made in the New design are kept when you switch.

### Changed
- The Classic design keeps the fixes made since: the © 2026 Silverlight DevTech line, the current version, the
  "Android-x86 9.0" name, slightly brighter small grey text for easier reading, and visible keyboard focus.
- The New design now lives at `new/` on the website. `run.ps1`, `triage.json` and `keycombos.json` stay where they
  were, so the one-line launcher and the desktop tool are unchanged. On phones the New design's top bar shows the
  switch next to the Contents button.

## [1.8.1] - 2026-12-11

### Changed
- Lazarus7 is now a Silverlight DevTech project: the copyright line in the licence, the website, the scripts and the downloads reads © 2026 Silverlight DevTech. It is still free and open source under the same MIT License.

## [1.8.0] - 2026-12-11

### Changed
- **The website is now laid out like a service manual.** Manual-paper light pages, or a charcoal "workbench at
  night" look when your system is set to dark. Clear Oxanium headings, easy-to-read Noto Sans text, safety-yellow
  labels and a contents list that shows where you are (a Contents button on phones).
- An **exploded-view drawing of the Stream 7** opens the page. Its eight numbered parts (screen, firmware, storage,
  battery, port, buttons, back label) each explain the one thing that matters for recovery and link to the right
  section. Point at a part in the key to find it in the drawing.
- Steps are set out as **numbered procedures** with an estimated time and the tools you'll need, and risky steps carry
  **yellow-and-black warning labels**. The use-at-your-own-risk disclaimer is now a large warning label under the
  title, and it's still in the footer.
- Ways to get the tool (release zip, `run.ps1`, the field guide, the source) are shown as labelled **parts bins**.
- Diagnose moves you to each new question and the result for keyboard and screen-reader users, shows its step
  ("Step 1 of 2"), and has a clearer message if its rules can't load.
- The operating-system chart marks each verdict with an icon as well as a colour, and turns into readable entries on
  phones instead of squashed columns.
- Copy buttons confirm "Copied" out loud for screen readers, and say what to do if the browser blocks copying.
- The logo has been redrawn to match the new look.

### Added
- **Before you begin**: a checklist (charged, backed up, recovery drive, serial noted, USB kit, disclaimer read) that
  remembers your ticks in this browser only, plus a **parts and requirements** table of what you need for USB work.
- **Diagnose results as a procedure card**: estimated time, tools needed and a warning when the steps can erase the
  tablet, with **Print** (prints just that procedure) and **Copy steps** (plain text, to keep next to the tablet).
- The site's fonts are stored in the repository, so the page loads no fonts from anywhere else. Their licences are in
  THIRD-PARTY-NOTICES.md.

### Fixed
- Wording: Android-x86 is now called "Android-x86 9.0" everywhere: in the tool's download messages (matching its
  menu), the guide, the site and this changelog.

## [1.7.1] - 2026-11-27

### Added
- **DISCLAIMER.md**: for information and help only, provided "as is" without warranty, used at your own risk, and the
  authors and contributors are not liable for damage or data loss.
- The tool shows the disclaimer on first start and asks you to accept it. It's remembered per machine, and asked
  again if the wording changes. Declining exits without changing anything.
- A disclaimer notice on the website (under the header and in the footer), at the top of the README and the guide,
  in NOTICE.md, in the tool's banner, and in every tablet-side script. DISCLAIMER.md is copied onto every Lazarus7
  stick.

## [1.7.0] - 2026-11-27

### Added
- **Kodi media center**: Deploy an OS → *Debian 12 i386 - Kodi media center*. The new
  `payload/linux/stream7-media-center.sh` installs Kodi 20, `inputstream-adaptive` and `i965-va-driver` (Bay Trail
  VA-API: H.264, MPEG-2 and VC-1 in hardware). It auto-logs into a *Lazarus7 Kodi* session, which rotates the
  portrait 800x1280 panel to landscape and maps the Goodix touchscreen to match. Options: `--rotate`,
  `--no-autologin`, `--user`.
- **Android-x86 9.0 (32-bit), experimental**: Deploy an OS downloads it from SourceForge. Both checksums must match:
  SHA-1 from android-x86.org's release note and MD5 from SourceForge. Its ISO ships `bootia32.efi` (checked), so the
  Stream 7 boots it. You're told to try Live mode first.
- Guide 5b (Kodi) and 5c (Android-x86), and a fuller OS table on the site and in the guide. LibreELEC, Bliss OS and
  PrimeOS are listed as not viable, with reasons.

### Changed
- "Deploy Linux" is now **Deploy an OS**.
- The USB builder reports success, so follow-up instructions appear only after a stick was actually built.

## [1.6.0] - 2026-11-27

### Added
- **Issue reporting through GitHub**: forms for *Report a problem*, *Request a feature* and *Tell us what worked*
  (real-hardware results). Each one is labelled for triage, and blank issues are off.
- **Report a problem / request a feature** in the tool's main menu opens a pre-filled form with your version and
  PC OS.
- Website: a **Feedback** section, plus a "Didn't solve it? Report it" link on every Diagnose result that fills in the
  diagnosis path.
- **Official downloads and support** links (HP Support, HP Stream 7 5701 drivers, Microsoft Windows 10, Debian) in the
  tool's "Where do I get recovery media?" menu, on the website and in the guide. Lazarus7 deliberately doesn't link to
  copies of HP or Microsoft recovery images.

## [1.5.0] - 2026-11-27

### Added
- **Slate 7 button combos** for each model (2800, Extreme, Plus, 4600/4601, VoiceTab, HD): recovery, fastboot,
  Rockchip loader / Tegra APX, factory reset, plus force-restart, safe mode, screenshot and `adb reboot` for all models.
  Each combo is labelled HP-confirmed, reported by owners, or generic. They're shown in Lazarus7 → Other HP tablets →
  Button combos and on the website, both read from `docs/keycombos.json`.
- **`Stream7-Repair.cmd`**, run from a Windows setup stick's Command Prompt (WinPE). For 0xc0000225 and black-screen
  boots, it lists the partitions and finds Windows (or flags BitLocker). It checks the WIMBoot links and the EFI/BCD
  boot files, and offers a read-only `chkdsk`. It rebuilds boot files with `bcdboot` only after you type `REPAIR`.
  Everything is logged to the stick.
- Diagnose: new Stream 7 symptoms **"HP logo, then a blank black screen"** and **"Error 0xc0000225"**, each with a
  step-by-step path. Boot loop is now its own entry.

## [1.4.0] - 2026-11-27

### Added
- **Save a recovery USB to this PC**: copies a recovery drive (made on the tablet, or HP's media) to
  `Documents\Lazarus7\Backups\`. It writes a SHA256 manifest of every file and re-reads the stick to prove the copy
  matches.
- **Rebuild from a saved backup**: Restore Windows lists your saved backups and verifies the backup before wiping
  the stick. It keeps the original volume label, then re-reads the new stick and checks every file against the
  manifest.
- **Where do I get recovery media?** explains the options for this tablet, in order. HP's Cloud Recovery Tool doesn't
  cover the Stream 7, and the tablet can't be flashed from a PC over USB.

### Changed
- CI: `actions/checkout` bumped to v7.

## [1.3.0] - 2026-11-27

### Changed
- Lazarus7 is now built around the **HP Stream 7 (TSW 7H) with Windows 8.1 with Bing**. The Android Slate 7 tools
  stay available under "Other HP tablets".
- Diagnose asks "which tablet?" with the Stream 7 first, and adds Windows 8.1 symptoms: Automatic Repair loop and
  forgotten sign-in. A working Windows 8.1 now goes to backup first, before any wipe.
- First aid covers F11 "Refresh your PC" / "Reset your PC" and the WIMBoot layout.
- Restore Windows recommends HP recovery media (factory 8.1, WIMBoot, drivers). It warns that Windows 10 is
  unsupported and may not activate with the 8.1 key, and can add a Stream 7 drivers folder to the stick.
- The tablet-side files moved to `lazarus7\windows\` and `lazarus7\linux\` on the stick.

### Added
- **Make a tablet toolkit USB**: copies the helpers onto an existing stick without erasing it.
- `Stream7-Check.cmd`, run on the tablet under Windows 8.1 or 10. It saves a private report (serial, product number,
  firmware Windows key, activation, WIMBoot, BitLocker, partitions). It can also turn off Fast Startup, open the
  Recovery Drive creator (to copy the recovery partition), and install drivers from `\Drivers`.

## [1.2.0] - 2026-11-27

### Added
- Website shows the current release version, its release date and when the site was last updated.
- Changelog section on the website, rendered from this file.
- Release workflow fails if the tag doesn't match the tool's version, and uses this changelog as the release notes.

## [1.1.0] - 2026-11-26

### Added
- GitHub Pages site: Diagnose wizard in the browser, WebUSB tablet identification, first aid, OS compatibility table.
- One-line web launcher: `irm https://lance6x5.github.io/Lazarus7/run.ps1 | iex`. It downloads the latest release,
  verifies its SHA256, installs to `%LOCALAPPDATA%\Lazarus7\<version>` and starts the wizard (`-DryRun` supported).
- Release workflow: pushing a `v*` tag runs the Pester tests, then publishes `Lazarus7.zip` and `Lazarus7.zip.sha256`.

### Fixed
- CI pins the Pester 3.4.0 that ships with Windows, so the tests run the same in CI as on a stock PC.

## [1.0.0] - 2026-11-26

### Added
- Interactive Windows wizard (`Lazarus7.cmd`) for the HP Stream 7 (TSW 7H) and the HP Slate 7 family.
- Diagnose: maps the tablet's symptoms to a concrete next step.
- Identify: read-only USB scan for Rockchip loader, Tegra APX, ADB/fastboot, and missing drivers.
- USB builder for the Stream 7's 32-bit UEFI: FAT32, checks for `BOOTIA32.EFI`, splits `install.wim` over 4 GB.
- Debian 12 i386 deployment with a SHA256-verified download, plus a tablet-side post-install script.
- Android tools: adb/fastboot (Google signature verified), sideload, flash, and the Rockchip flasher flow.
- Dry-run mode, typed confirmations before destructive steps, Pester tests, field guide.

[1.9.1]: https://github.com/lance6x5/Lazarus7/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/lance6x5/Lazarus7/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/lance6x5/Lazarus7/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/lance6x5/Lazarus7/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/lance6x5/Lazarus7/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/lance6x5/Lazarus7/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/lance6x5/Lazarus7/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/lance6x5/Lazarus7/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/lance6x5/Lazarus7/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/lance6x5/Lazarus7/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/lance6x5/Lazarus7/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/lance6x5/Lazarus7/compare/1e4055e...v1.1.0
[1.0.0]: https://github.com/lance6x5/Lazarus7/commit/1e4055e
