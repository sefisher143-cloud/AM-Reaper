# Ziggy BQ16 Pro custom builds — unofficial fork notes

This branch (`Dev-Uni`) is a **personal, unofficial, experimental build** derived
from **Reaper v4.5.1** by **TheUnboundDeveloper** (upstream:
`TheUnboundDeveloper/AM-Reaper`, tag `v4.5.1-beta-BQ16_PRO`, commit
`f831ee5d12eda0f38f38f0582ab3f398d7b6a8c8`). It is not an official Reaper
release, is not endorsed by or affiliated with the Reaper maintainer, and is
not intended to be presented as such.

All Reaper work, the patch series, tooling, documentation, and licensing remain
credited to the Reaper project and its upstreams (Asuswrt-Merlin by Eric
Sauvageau, ASUS, and the OpenWrt/Tomato/Broadcom GPL lineage). See `LICENSE`,
`LICENSE.reaper`, and `THIRD-PARTY-NOTICES.md` for the governing terms. GPL v2
applies to the GPL-covered portions; the complete corresponding source is this
public repository (pinned base commit + `patches/` + `overlays/`).

## What is different on this branch

Six additive Ziggy patches on top of the upstream v4.5.1 series (upstream
patches 0001–1152), keeping the published series gapless at 0001–1158:

- `patches/1153-ziggy-bq16pro-standalone-defaults-no-aimesh-hunt.patch` —
  BQ16_PRO factory defaults `x_Setting=1` / `w_Setting=1` so the box boots
  standalone and does not auto-hunt AiMesh onboarding.
- `patches/1154-ziggy-bq16pro-ipv6-service-dhcp6-default.patch` —
  BQ16_PRO factory IPv6 Native DHCPv6 on (`ipv6_service=dhcp6`).
- `patches/1155-ziggy-bq16pro-blank-ipv6-wan-prefix-default.patch` —
  BQ16_PRO factory `ipv6_prefix_len_wan=""` so the ISP-delegated prefix is
  accepted.
- `patches/1156-ziggy-bq16pro-captcha-off-default.patch` —
  BQ16_PRO factory `captcha_enable=0` so a reset comes up without login CAPTCHA.
- `patches/1157-ziggy-bq16pro-disable-hidden-aimesh-vifs.patch` —
  BQ16_PRO keeps the hidden AiMesh prelink VIF (`wl1.5`, 6 GHz) and onboarding
  VIF (`wl3.4`, 2.4 GHz) off the air after every wireless restart, instead of
  letting `set_mssid_prelink_bss_enabled()` / `set_onboarding_vif_bss_enabled()`
  regenerate `bss_enabled=1`.
- `patches/1158-ziggy-bq16pro-6ghz2-radio-off-default.patch` —
  BQ16_PRO factory `wl2_radio=0`, so the 6 GHz-2 radio is off after a factory
  reset; the later EBG15/EBG19-only `wl2_radio` entry does not apply here.

All six are gated `#if defined(BQ16_PRO)`; other models keep stock behavior.
The upstream v4.5.1 series already carries the Wallguard HaGeZi author-mirror /
GitLab fallback (patch 1142), so the old Ziggy Wallguard patch is not repeated.
The earlier experimental MLO preset and MLO Fronthaul (`apm_mlo`) patches remain
intentionally not carried on this branch.

Everything else is upstream Reaper v4.5.1 (`Dev-Uni` pin
`f831ee5d12eda0f38f38f0582ab3f398d7b6a8c8`, plus its BQ16_PRO overlay and
platform archive). The upstream v4.5.1 tag build is made on top of the 1152
upstream patches; this branch applies 1,158 published patches (1,152 upstream +
6 Ziggy patches, numbered 0001–1158).

## Build

Dispatch `.github/workflows/public-build.yml` on this branch with:

- `model: BQ16_PRO`
- `variant: MCP` (or `noMCP`)
- `version: v4.5.1` (upstream series version; the branch is `Dev-Uni`, so the
  image is stamped `Reaper_v4.5.1_BETA`)
- `publish: false` (never publish this personal build)

The branch is `Dev-Uni` so the build gets the `_BETA` channel stamp; publishing
jobs are skipped because `publish` is false and the branch is our fork. The
workflow pin matches upstream v4.5.1 (`Reaper_v4.5.1`), and passing
`version=v4.5.1` on dispatch resolves the assertion to `Reaper_v4.5.1`.

## Status and caveats

- Personal test firmware for Ziggy's BQ16 Pro units. **No warranty**, use at
  your own risk; keep a recovery path ready.
- Not published: no GitHub Release is created, no tag is pushed, and the
  router update manifest is not modified. Builds are Actions artifacts only.
- Closed vendor components (Broadcom/ASUS/Trend Micro/Tuxera) are not in this
  repository and are licensed for genuine ASUS hardware only.
- Any problem with this fork belongs to me, not the Reaper maintainer — please
  do not report issues caused by these six patches upstream.
