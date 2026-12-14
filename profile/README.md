# OIM Media

**OIM (Object Interactive Media)** is an open specification and cross-platform ecosystem for decoupled, signed, and multilingual visual media. Every `.oim.png` file keeps a standard PNG fallback while storing live, accessible typography, vector geometries, animations, palettes, and translations inside metadata verified locally by compliant viewers.

<p align="center">
  <a href="https://oim.media" target="_blank" rel="noopener noreferrer">
    <img src="https://raw.githubusercontent.com/oim-media/.github/main/brand-assets/github-oim-1280x640.png" alt="OIM — Interactive images that speak every language" width="760" />
  </a>
</p>

## See OIM Native in Action

<p align="center">
  <a href="https://github.com/oim-media/oim-native">
    <img src="https://raw.githubusercontent.com/oim-media/oim-native/main/assets/demo-store.gif" alt="Animated OIM poster switching languages natively with zero WebView at 7.7 ms per frame" width="760" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/oim-media/oim-native">
    <img src="https://raw.githubusercontent.com/oim-media/oim-native/main/assets/demo-parity.png" alt="OIM 2.0 48/48 visual parity between Web and Native Rust/C/.NET/Python" width="760" />
  </a>
</p>

## Repositories

| Repository | Purpose |
|---|---|
| [`oim-media/oim`](https://github.com/oim-media/oim) | Open specification, conformance vectors, CLI, `<oim-player>`, React & Markdown packages, Rust/Flutter/Android SDKs, and native viewers. |
| [`oim-media/oim-native`](https://github.com/oim-media/oim-native) | Native PC/systems SDK: pure-Rust CPU renderer (`oim-render`), C ABI (`liboim` + `oim.h`), `.NET` (`OimMedia.Native`), and Python (`oim-render`) — 48/48 OIM 2.0 parity, zero WebView. |
| [`oim-media/mcp`](https://github.com/oim-media/mcp) | Official MCP Registry manifest and documentation for the remote OIM Model Context Protocol server (`https://mcp.oim.media/mcp`). |
| [`oim-media/antigravity-plugin`](https://github.com/oim-media/antigravity-plugin) | Official Google Antigravity plugin with MCP connector and design skills. |
| [`oim-media/penpot-plugin`](https://github.com/oim-media/penpot-plugin) | Export Penpot designs as interactive, multilingual `.oim.png` images. |
| [`oim-media/storefront`](https://github.com/oim-media/storefront) | 10-language e-commerce storefront powered by signed `.oim.png` banners and product cards ([shop.oim.media](https://shop.oim.media)). |
| [`oim-media/mark`](https://github.com/oim-media/mark) | Multilingual astronomy encyclopedia powered by Astro, Markdown, and `@oim-media/remark-oim` ([mark.oim.media](https://mark.oim.media)). |
| [`oim-media/svg-to-lottie`](https://github.com/oim-media/svg-to-lottie) | Zero-dependency converter turning SVG icons into animated Lottie JSON with draw-on and motion presets. |

## Packages & Registries

| Registry | Packages / Artifacts |
|---|---|
| `npm` | [`@oim-media/player-oim`](https://www.npmjs.com/package/@oim-media/player-oim), [`@oim-media/react`](https://www.npmjs.com/package/@oim-media/react), [`@oim-media/remark-oim`](https://www.npmjs.com/package/@oim-media/remark-oim), [`@oim-media/core`](https://www.npmjs.com/package/@oim-media/core), [`@oim-media/spec`](https://www.npmjs.com/package/@oim-media/spec), [`@oim-media/cli`](https://www.npmjs.com/package/@oim-media/cli) |
| `crates.io` | [`oim-media`](https://crates.io/crates/oim-media), [`oim-render`](https://crates.io/crates/oim-render) |
| `NuGet` | [`OimMedia.Native`](https://www.nuget.org/packages/OimMedia.Native) |
| `PyPI` | [`oim-render`](https://pypi.org/project/oim-render/) |
| `pub.dev` | [`oim_flutter`](https://pub.dev/packages/oim_flutter) |
| `Maven Central` | [`media.oim:oim-sdk`](https://central.sonatype.com/artifact/media.oim/oim-sdk) |
| `GitHub Releases` | [Native desktop & mobile viewers](https://github.com/oim-media/oim/releases) · [`liboim` C/C++/C#/Python binaries + `oim.h`](https://github.com/oim-media/oim-native/releases) |

## Links

- Website: [oim.media](https://oim.media)
- Live Demos: [shop.oim.media](https://shop.oim.media) · [mark.oim.media](https://mark.oim.media)
- Documentation: [English](https://oim.media/docs/) · [Español](https://oim.media/docs/es/)
- Interactive Editor: [studio.oim.media](https://studio.oim.media)
- Remote MCP Server: [mcp.oim.media/mcp](https://oim.media/docs/api/mcp)
- Community Discord: [discord.gg/FmawxUnF](https://discord.com/invite/FmawxUnF)
- Security Contact: `devs@oim.media`

## Programs & Recognition

<p>
  <a href="https://www.nvidia.com/startups/" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/oim-media/.github/main/brand-assets/nvidia-inception-badge.svg" alt="NVIDIA Inception Program Member" height="44" /></a>
  &nbsp;
  <a href="https://origintech.live/products/oim" target="_blank" rel="noopener noreferrer"><img src="https://origintech.live/badge.svg" alt="OIM — featured on Origin Tech" width="200" height="44" /></a>
</p>

## Support & License

- Support open-source development via [Buy Me a Coffee](https://buymeacoffee.com/jxue).
- The OIM open specification, core packages, SDKs, and reference viewers are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).