# `packages/modules/Wifi` — VoltageOS 17 Fork (`camellia`)

Forked from [VoltageOS/packages_modules_Wifi](https://github.com/VoltageOS/packages_modules_Wifi) (`17`) for Xiaomi `camellia` (MT6833 `wlan_drv_gen4m`).

## Changes on `voltage-17`

- `2c0ef156f7` — `camellia: apply wifi_mtk_configurechip_quirk`: Treats Android-13-era MTK vendor HAL empty chip capability/radio combination queries as non-fatal during `configureChip()`.
- `757013ab9d` — `camellia: apply wifi_countrycode_chip_fallback`: Falls back to setting the regulatory country code via the vendor HAL (`mtk_cfg80211_vendor_set_country_code`) when `wpa_supplicant` `driver_cmd` is unavailable.
- `c48f0abce9` — `camellia: apply wifi_softap_share_sta_channel`: Aligns SoftAP band/channel with an active STA Wi-Fi connection so `camellia`'s single 1x1 non-DBDC radio avoids MCC throughput/latency degradation.

## Credits

- **[AOSP](https://android.googlesource.com/platform/packages/modules/Wifi)** & **[VoltageOS](https://github.com/VoltageOS)** — Base Wi-Fi mainline module.
- **[cristidclxvi](https://github.com/cristidclxvi)** — `wifi_mtk_configurechip_quirk.patch` & `wifi_countrycode_chip_fallback.patch`.
- **[fieldmar](https://github.com/fieldmar)** — `wifi_softap_share_sta_channel.patch` repeater-mode hotspot fix.
- **[sksalapur](https://github.com/sksalapur)** — VoltageOS 17 (`voltage-17`) integration.
