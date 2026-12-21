<p align="center">
    <img src="https://github.com/rose-pine/rose-pine-theme/raw/main/assets/icon.png" width="80" />
    <h2 align="center">Rosé Pine for T3 Code HarmonyOS NEXT</h2>
</p>

<p align="center">All natural pine, faux fur and a bit of soho vibes for T3 Code on HarmonyOS NEXT — 100% compatible with VS Code <code>*-color-theme.json</code></p>

## VS Code Compatible Themes (`themes/`)

T3 Code HarmonyOS NEXT natively parses standard **VS Code Color Theme JSON / JSONC** (`*-color-theme.json`) and **T3 Code `version: 1` theme JSON**:

- `themes/rose-pine-dawn-color-theme.json` — **Rosé Pine Dawn** (light, `#faf4ed`, `#575279`, Rose `#d7827e` accent)
- `themes/rose-pine-moon-color-theme.json` — **Rosé Pine Moon** (dark, `#232136`, `#e0def4`, Rose `#ea9a97` accent)
- `themes/rose-pine-color-theme.json` — **Rosé Pine Main** (dark, `#191724`, `#e0def4`, Rose `#ebbcba` accent)

Also includes ArkTS & JSON token exports under `dist/` (`dist/RosePineTheme.ets`, `dist/rose-pine*.json`).

## Usage

### In T3 Code HarmonyOS NEXT
- **Built-in**: **环境与设置 → 主题 → Rosé Pine** (`Dawn 晨曦 / Moon 月色`) or **Rosé Pine Main** (`Dawn 晨曦 / Main 深空`).
- **Import any VS Code / T3 theme**: Open **环境与设置 → 导入 VS Code / T3 主题**, select a `.json` file or paste any raw GitHub `*-color-theme.json` URL.

### In Other HarmonyOS NEXT (ArkTS / ArkUI) Apps
Use `themes/*.json` with `VsCodeThemeAdapter.ets`, or import `dist/RosePineTheme.ets` directly.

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

## License

Independent original contributions by noahhhi are covered by [MITNC-1.0](LICENSE). The Rosé Pine template, palette/tokens, and upstream-derived theme material remain under [Rosé Pine’s original MIT license](LICENSES/Rose-Pine-MIT.txt).
