# CEL Studio

Official **signed stable GA binary distribution** repository for **[CEL Studio](https://www.cel-studio.io)** by **e-Component Computing LLC**.

> **Binaries Only** — This repository contains no application source code. Only verified, signed **General Availability (`STABLE`)** release binaries and checksums are published under [Releases](https://github.com/e-component/cel-studio/releases) starting with **v1.0.0 GA**.

## Ecosystem & Links

- **Product & Downloads**: [https://www.cel-studio.io/en/download](https://www.cel-studio.io/en/download)
- **Technical Documentation**: [https://www.cel-studio.io/en/docs](https://www.cel-studio.io/en/docs)
- **Go Open-Source Engine**: [`github.com/e-component/cel-queryengine`](https://github.com/e-component/cel-queryengine)
- **.NET 8 / 9 Open-Source Engine**: [`github.com/e-component/cel-queryengine-dotnet`](https://github.com/e-component/cel-queryengine-dotnet)
- **VS Code Extension**: [CEL Studio Playground](https://marketplace.visualstudio.com/items?itemName=e-component.vscode-cel-studio)

## Verifying Downloads

Every GA release includes `SHA256SUMS.txt` alongside the platform installers (macOS `.dmg`, Windows `.exe`/`.msi`, Linux `.AppImage`/`.deb`, and `cel-cli` archives).

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Issues & Support

Report bugs or feature requests via [GitHub Issues](https://github.com/e-component/cel-studio/issues) or [https://www.cel-studio.io](https://www.cel-studio.io).
