# Calendar publication record

Updated: 2026-12-07T21:42:00+08:00

## Package

- Package: `cardputerzero-calendar` (renamed from `calendar` to avoid colliding with Debian's `calendar` package `12.1.8` / `12.1.8+b1` from `bsdmainutils`, fixing <https://github.com/CardputerZero/cardputerzero.github.io/discussions/82>).
- Version: `0.1.6-m5stack1`; architecture: `arm64`.
- File: `artifacts/publish-20261207/cardputerzero-calendar_0.1.6-m5stack1_arm64.deb` (`721452` bytes).
- Package SHA-256: `bdd8894baebb87be21e0f441a29f7de25c40c3a1c618b50630e972ec25c56529`.
- Executable SHA-256: `f58ee8188595445095048b147971e6ae96191da3f42fb007f53b502e9fe5749a` (unchanged from the verified 0.1.5 device build).
- Maintainer: `Zhu Zhe <1917345+zhuzhe1983@users.noreply.github.com>`.
- APPLaunch entry: `usr/share/APPLaunch/applications/calendar.desktop`.
- Executable: `usr/share/APPLaunch/bin/M5CardputerZero-Calendar`.
- Icon in `.deb`: `usr/share/APPLaunch/share/images/calendar.png`.
- Transition relationships: `Replaces: calendar (<< 1.0)` and `Conflicts: calendar (<< 1.0)` so `dpkg` cleanly replaces prior CardputerZero `calendar` (`0.1.x`) installs while coexisting harmlessly with Debian's BSD `calendar` (`12.1.8` / `12.1.8+b1`).
- Repacked with `dpkg-deb -Zxz --root-owner-group`, `Installed-Size: 3076`, matching full Debian version, and discovered runtime dependencies. No system service is included.
- Buffer asset: <https://github.com/zhuzhe1983/packages/releases/download/czdev-buffer/cardputerzero-calendar_0.1.6-m5stack1_arm64.deb> (`721452` bytes, SHA-256 `bdd8894baebb87be21e0f441a29f7de25c40c3a1c618b50630e972ec25c56529`).
- Existing uncommitted calendar implementation changes in `main/` have been preserved untouched.

## Listing

- Public source: <https://github.com/CardputerZero/Calendar>.
- Uploader: `zhuzhe1983`; author: `Zhu Zhe`; license: `MIT`; hide email: `true`.
- Categories: `System Tools`, `Lifestyle`.
- Share code: `CALE`; historical UUID: `ff2ee91e-c334-5a5d-8b91-725c59c08294`.
- Summary: Compact calendar with ICS sync, lunar dates, regional holidays, and almanac.
- Description and localized copy: see `app-builder.json`.
- Permissions: network true; camera, microphone, IMU, additional hardware, background service, external display all false.
- Icon: `share/images/calendar.png`, 256 × 256.
- Screenshots: `store/screenshots/calendar-status-320x170.png`, `store/screenshots/calendar-subscriptions-zh-320x170.png`, `store/screenshots/calendar-source-edit-zh-320x170.png`, `store/screenshots/calendar-status-20260825-055239-320x170.png`. All are clean 320 × 170 PNGs and have been visually checked for private content.

## History and review

- Prior release: <https://github.com/CardputerZero/packages/pull/135>, 0.1.5, merged 2026-08-24.
- The store deliberately removed all applications on 2026-10-12 (commit `e107f92bdd39984f6cd872254e6ad505f2b9c0f6`) to restart submission and review. This submission therefore needs fresh maintainer review and a physical-device video showing launch, use and exit.
- Historical first publication: `2026-05-14T23:16:38+08:00`; share code and UUID recovered from the previously accepted store metadata.
- User explicitly requested submission in this conversation.
- Local strict package/listing preflight: passed.
- Official CLI/server-policy preflight: passed.
- Real-device installation/launch: passed; backup `/home/pi/calendar-backups/20261125-225923`. Installed executable checksum matches; all ldd libraries resolved. Verified English, Simplified Chinese and Japanese framebuffer rendering, date navigation, manager, short Esc back and long Esc clean exit. APPLaunch user service restored active.
- Submit route: official AppBuilder Python `czdev`, revision `042356c579d728d684eccb68ed9f8669a32822bc`; task-local copy also carries the historical UUID and first publication date through its source metadata loader.
- Publish PR: <https://github.com/CardputerZero/packages/pull/836>, head `2434f981039201fcb691071df2d89c8fbf8d4729`; capture and validate jobs completed successfully, but the bot explicitly reports `Validation skipped` for this same-repository maintainer PR. That job is not evidence of a full third-party policy run; strict local checks and the CLI store-policy precheck passed. Open, awaiting real-device video and maintainer review.
- Physical-device video: pending.

## Reinstalled device check — 2026-11-27

The frozen `0.1.5-m5stack1` submission was installed on the reflashed
CardputerZero. Its package and installed executable SHA-256 values match
the release above. The application launched through APPLaunch as UID1000;
the actual 320×170 framebuffer showed the calendar month and management
pages. Short Esc returned and long Esc exited to the active user launcher.
This was a startup/input smoke check, without configuring subscriptions or
claiming calendar-sync acceptance.

The pre-install backup is `/home/pi/three-app-backups/20261127T123022Z`.
The new image had no previous Calendar package or configuration. Existing
uncommitted calendar implementation work remains separate from this source
synchronization; it has not been discarded or silently released.

## Debian package rename fix — 2026-12-07

- Reported issue: <https://github.com/CardputerZero/cardputerzero.github.io/discussions/82> — Debian Bookworm/Trixie (Raspberry Pi OS) ships a BSD reminder package named `calendar` (`12.1.8` / `12.1.8+b1` from `bsdmainutils`). Running `apt upgrade` or **Updoit** upgraded CardputerZero's `calendar` (`0.1.5-m5stack1`) to Debian's `12.1.8+b1`, removing `/usr/share/APPLaunch/bin/M5CardputerZero-Calendar` and `/usr/share/APPLaunch/applications/calendar.desktop`.
- Fix: renamed Debian package to `cardputerzero-calendar` (`0.1.6-m5stack1`, `arm64`), added `Replaces: calendar (<< 1.0)` and `Conflicts: calendar (<< 1.0)`, and withdrew `pool/main/calendar/` in the same submission while preserving `title: "Calendar"`, `share_code: "CALE"`, `uuid: "ff2ee91e-c334-5a5d-8b91-725c59c08294"`, `published_at: "2026-05-14T23:16:38+08:00"`, icon, and screenshots.
- Binary reused unchanged: `M5CardputerZero-Calendar` SHA-256 `f58ee8188595445095048b147971e6ae96191da3f42fb007f53b502e9fe5749a` (exact binary verified on physical hardware in PR #836 and the 2026-11-27 reflashed device check). Physical device `192.168.199.179` was unreachable during this repack; isolated `dpkg --install` tests verified all three scenarios: replacing old `calendar` (`0.1.5-m5stack1`), installing alongside Debian `calendar` (`12.1.8+b1`), and installing Debian `calendar` (`12.1.8+b1`) after upgrading from `0.1.5-m5stack1`.
- Preflight: `prepublish_check.py` (`PASS`), upstream `install_path_policy.py` (`PASS`), upstream `store_meta_policy.py` (`0 errors, 0 warnings`), and local `catalog_cleanup.py plan` (`cardputerzero-calendar` active, `calendar_0.1.5-m5stack1_arm64.deb` withdrawn).
- Submit route: contributor fork `zhuzhe1983/packages:publish/cardputerzero-calendar-0.1.6-m5stack1` (`912c01de9ebbb38e5c5e0f4ea628dbd48db3a10d`) → `CardputerZero/packages:main`.
- Publish PR: <https://github.com/CardputerZero/packages/pull/1393> (`OPEN`, awaiting maintainer review/merge because `cardputerzero-calendar` is a new package name; includes the physical-device video from PR #836).
- Actions runs:
  - Validate Package PR (`SUCCESS`): <https://github.com/CardputerZero/packages/actions/runs/47833424954>
  - Comment Package Validation (`SUCCESS`, `## ✅ Package Validation Passed`, 0 errors, 0 warnings): <https://github.com/CardputerZero/packages/actions/runs/47833505427>
- Status: `validated PR open — awaiting maintainer merge and catalog deployment`.
