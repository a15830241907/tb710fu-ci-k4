# Self-Build Provenance: K4 + PR #91 (Wi-Fi group cipher / named scan / rejoin fix)

This branch `exp/wifi-pr91-k4` is built for Lenovo TB710FU (SM8650Q-AB, 12 GiB RAM) macOS 27.3.

## Exact source formula
- Base: K4 commit `3e6d2983086c750c67f99f60027ff43196c0c186`
  - `limingerf/UniXNU-tb710fu` `dev` `a5a040f2e88b02248a1cbfa9b6ed96a29e631d82`
  - + PR #86 (`2a38ead0c33db979753250ca0b32a4f52e3ea863`)
  - + PR #87 (`41c7b76cfe61994d67975bd58e51b8737be3103f`)
  - + K4 runtime sleep kill-switches and 4 KiB page policy (`PGSHIFT=12`, `CONFIG_XNU_NATIVE_CS_HASH_CACHE=y`)
- Merged: PR #91 (`fix/wifi-rejoin-region`, author `imisslc2016`), head `55e468711812da293acf3938d6ed97bca9bc6950`
  - Origin commits: `6487143e4df6` (named scans & auto-join across radio/sleep), `b322023d335d` (region tracking & 802.11d consensus), `5dc4d8202e05` (WiFiRegion source tool), `55e46871` (manual hint default off).
  - Merge base with K4: `a5a040f2e88b02248a1cbfa9b6ed96a29e631d82` (identical to K4's official dev base).

## Root cause addressed (source-verified)
1. `Tb710fuWifiApple80211.cpp` `kCardCaps` in K4 lacked bit 1 (TKIP capability) and bit 22 (explicit-SSID scan via request 86).
   Home router SSIDs `101` and `101-5G` are configured as mixed WPA/WPA2 (`TKIP+AES`), whose RSN group cipher is TKIP.
   `airportd` rejects APs whose group cipher is not advertised in card capabilities and never issues `kAssoc` (uc type 20).
   PR #91 adds bits 1 and 22 (`{1, 2, 3, 6, 9, 10, 14, 17, 19, 22, 46}`) and fixes explicit SSID scan parsing (`tb710fu_wifi_scan_names`) and busy admission (`EBUSY` instead of false success on an overlapping scan).
2. `nw_supplicant_frontend.c` `install_profile` in K4 listed TKIP in `pairwise` unicast, while `sheng_set_key` supports TKIP only as a group cipher.
   PR #91 removes TKIP from `pairwise` (`CCMP GCMP-256 GCMP CCMP-256`) while keeping TKIP group support.
3. PR #91 also fixes menu-scan overlap with auto-join and country detection (`00` -> CN via native 11d / country IE evidence).
   Manual user country hints stay OFF (`TB710FU_WIFI_USER_COUNTRY` not set); stored preference file is absent on device so `nw_region_restore()` is a no-op.

## Preserved unchanged from K4
- `configs/tb710fu_macos_defconfig` (4 KiB pages + native CS hash cache)
- `manifests/bootargs.toml`, `package/Tb710fuCpuFreq.cpp`, `package/GopDisplaySupport.cpp`
- ADT, CPU core table, `unixnu.toml` (M2 memory + D120 display runtime settings), UEFI, Data seed, user passwords, AVB keys (handled offline only, never committed).

Upstream-Ref: limingerf/UniXNU-tb710fu@a5a040f2e88b02248a1cbfa9b6ed96a29e631d82
Origin-Commit: imisslc2016/UniXNU-tb710fu@55e468711812da293acf3938d6ed97bca9bc6950 (PR #91)
