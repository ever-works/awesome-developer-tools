## Details

- Checks a built npm package before release: the promised files are packed, the Wasm and package sizes stay within a budget, and the exported function signatures and host imports still match the previous release
- Works on Wasm built from Rust, C++ or other languages, and writes a JSON report that can fail a CI job
- Packages Blood code as WebAssembly npm modules with JavaScript loaders and TypeScript declarations
- A GitHub Action is available for packages without host imports; the CLI covers the rest
- Needs Node.js 20 or later

## Pricing

Free. Open source under the MIT license.

## Links

- GitHub: <https://github.com/z99wE/BloodKit>
- npm: <https://www.npmjs.com/package/@viktosou/bloodkit>
