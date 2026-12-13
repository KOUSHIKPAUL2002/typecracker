# Contributing to Typecracker

Typecracker is MIT-licensed. Bug reports, ideas and pull requests are welcome.

## Report a bug or suggest a feature

Open an issue with the matching template. For bugs, include your Windows version and your Typecracker version (**Settings -> Updates**).

## Set up

You need Node.js 22+, Rust (stable), Visual Studio 2022 C++ Build Tools and the WebView2 Runtime.

```powershell
npm install
npm run dev      # full desktop app in dev mode
```

## Before you open a pull request

```powershell
npm test
cargo test --manifest-path src-tauri\Cargo.toml
```

## Rules

- Keep each pull request small and focused.
- Add every piece of UI text to **both** the English and Spanish dictionaries in `src/i18n/`.
- Font install and system-font protection code protects people's Windows setup. If you change it, describe exactly how you tested it.
- Do not add fonts you do not have the right to redistribute.

## License

By contributing, you agree your contribution is licensed under the MIT License.
