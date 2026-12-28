# Ziggy BQ16 Pro build — unofficial fork notes

This branch (`phase-b`) is a **personal, unofficial, experimental build** derived
from **Reaper v4.0.0** by **TheUnboundDeveloper** (upstream:
`TheUnboundDeveloper/AM-Reaper`). It is not an official Reaper release, is not
endorsed by or affiliated with the Reaper maintainer, and is not intended to be
presented as such.

All Reaper work, the patch series, tooling, documentation, and licensing remain
credited to the Reaper project and its upstreams (Asuswrt-Merlin by Eric
Sauvageau, ASUS, and the OpenWrt/Tomato/Broadcom GPL lineage). See `LICENSE`,
`LICENSE.reaper`, and `THIRD-PARTY-NOTICES.md` for the governing terms. GPL v2
applies to the GPL-covered portions; the complete corresponding source is this
public repository (pinned base commit + `patches/` + `overlays/`).

## What is different on this branch

Seven small additive patches on top of the upstream v4.0.0 series, scoped to
my own Ziggy `BQ16_PRO` test unit:

- `patches/1082-ziggy-bq16pro-standalone-defaults-no-aimesh-hunt.patch` —
  BQ16_PRO factory defaults `x_Setting=1` / `w_Setting=1` so the box boots
  standalone and does not auto-hunt AiMesh onboarding.
- `patches/1083-version-Reaper_v4.0.0z.patch` — version tag `Reaper_v4.0.0z`
  to distinguish this fork build from the unmodified `Reaper_v4.0.0` control.
- `patches/1084-ziggy-bq16pro-ipv6-defaults.patch` — BQ16_PRO factory IPv6
  defaults: Native DHCPv6 on, WAN prefix length blank (ISP-delegated), LAN
  prefix length 64, DHCP-PD on, IPv6 DNS blank/auto.
- `patches/1085-ziggy-bq16pro-captcha-off-default.patch` — BQ16_PRO factory
  default `captcha_enable=0` so a factory reset comes up with login CAPTCHA off.
- `patches/1086-ziggy-bq16pro-mlo-defaults.patch` — BQ16_PRO factory MLO
  layout on 2.4 + 5 + 6 GHz-1 with 6 GHz-2 radio off (`mld0_ifnames`,
  `mlo_bh_band`, `wl_mlo_config`, `mlo_map`, `mlo_config`), one main network
  across those three radios at first setup. Smart Connect is left at its
  SDN-managed default (the boot path recomputes it for a multi-band main
  network).
- `patches/1087-ziggy-bq16pro-6ghz1-320mhz-and-fronthaul-defaults.patch` —
  BQ16_PRO factory radio defaults: 6 GHz-1 fixed 320 MHz on channel 37,
  range 320-1 (`wl1_bw=6`, `wl1_chanspec=6g37/320-1`), MLO Fronthaul for
  Clients off (`apm_mlo=0`), and active `wl2_radio=0` (moved out of patch
  1086's EBG15/EBG19-only block, which is not compiled for BQ16_PRO).
- `patches/1088-ziggy-bq16pro-factory-reset-keep-6ghz1-320mhz-default.patch` —
  keep the fixed 6 GHz-1 default (`wl1_chanspec=6g37/320-1`, `wl1_bw=6`)
  through the factory-reset first boot: each early internal `wlconf()` in
  `rc` runs `wl_check_chanspec()`, which scans all radios in `wl_ifnames`,
  before the driver has its 6 GHz-1 320 MHz parameters and otherwise zeroes
  the default to Auto. The guard holds the value out of every other radio's early
  internal call while wl1's own call validates and applies it, guarded to
  BQ16_PRO's `restore_defaults` pass and the exact
  `6g37/320-1` value.

Everything else is upstream Reaper v4.0.0 (`Uni-Main` pin
`fbc7afb6eabc28c6d385642206345d0df6005840`).

## Status and caveats

- Personal test firmware for a single ASUS ZenWiFi BQ16 Pro unit. **No
  warranty**, use at your own risk; keep a recovery path ready.
- Not published: no GitHub Release is created, no tag is pushed, and the
  router update manifest is not modified. Builds are Actions artifacts only.
- Closed vendor components (Broadcom/ASUS/Trend Micro/Tuxera) are not in this
  repository and are licensed for genuine ASUS hardware only.
- Any problem with this fork belongs to me, not the Reaper maintainer — please
  do not report issues caused by these seven patches upstream.
