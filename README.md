<p align="center">
    <img src="https://github.com/rose-pine/rose-pine-theme/raw/main/assets/icon.png" width="80" />
    <h2 align="center">Rosé Pine for T3 Code HarmonyOS NEXT</h2>
</p>

<p align="center">All natural pine, faux fur and a bit of soho vibes for T3 Code on HarmonyOS NEXT (ArkTS / ArkUI)</p>

## Variants

- `dist/rose-pine.json` — **Rosé Pine** (dark, `#191724`)
- `dist/rose-pine-moon.json` — **Rosé Pine Moon** (dark, `#232136`, default dark palette in T3 Code HarmonyOS)
- `dist/rose-pine-dawn.json` — **Rosé Pine Dawn** (light, `#FAF4ED`, recalibrated high-contrast 3-step elevation & Pine `#286983` accent)
- `dist/RosePineTheme.ets` — Ready-to-import ArkTS `RosePinePalette` definitions (`ROSE_PINE_DAWN`, `ROSE_PINE_MOON`, `ROSE_PINE_MAIN`) including semantic Rosé Pine icon tint tokens (`iconPine`, `iconIris`, `iconRose`, `iconGold`, `iconFoam`, `iconLove`).

## Usage

### In T3 Code HarmonyOS NEXT
Rosé Pine (`Dawn 晨曦` light / `Moon 月色` dark) is built into T3 Code HarmonyOS NEXT as the default preset under **环境与设置 → 内置主题 → Rosé Pine**.

### In Other HarmonyOS NEXT (ArkTS / ArkUI) Apps
Copy `dist/RosePineTheme.ets` into your `entry/src/main/ets/theme/` directory and import `ROSE_PINE_DAWN`, `ROSE_PINE_MOON`, or `ROSE_PINE_MAIN`.

## Thanks to

- [noahhhi](https://github.com/noahhhi)
- [Rosé Pine](https://rosepinetheme.com)

## Contributing

<!-- BLOOM_BUILD_START -->
This theme follows the [Rosé Pine template](https://github.com/rose-pine/rose-pine-template) and [bloom](https://github.com/rose-pine/rose-pine-bloom) conventions:

```sh
bloom build template.json --output dist --prefix $ --format hex
```
<!-- BLOOM_BUILD_END -->
