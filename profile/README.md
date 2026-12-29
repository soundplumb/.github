# SoundPlumb

SoundPlumb reads Unity scenes, prefab variants, Odin serialized assets, animation clips, timelines, C# scripts, FMOD XML metadata, and compiled `.bank` files offline without opening Unity. It flags broken sound links, measures extra duplicate audio across banks, and stops on corrupted XML or dynamic C# lookups before you delete any event.

<p><img src="https://raw.githubusercontent.com/soundplumb/.github/main/assets/demo_preview.gif" alt="SoundPlumb offline scan and HTML report preview" width="840"></p>

Visit [https://soundplumb.mellowdata.net](https://soundplumb.mellowdata.net) for full documentation, download checksums, and licensing. Published by Mellow Data.

## Repositories

- [soundplumb/soundplumb](https://github.com/soundplumb/soundplumb): prebuilt CLI releases, checksums (`SHA256SUMS.txt`), and quickstart notes.
- [soundplumb/fmod-audit-action](https://github.com/soundplumb/fmod-audit-action): GitHub Action (`@v1`) for `Studio + CI` and `Agency` plans with inline check annotations and Step Summary tables on private repositories (no GHAS required).
- [soundplumb/unity-bridge](https://github.com/soundplumb/unity-bridge): optional MIT playtest coverage logger for Unity (`dev.soundplumb.unity-bridge`).
- [soundplumb/homebrew-tap](https://github.com/soundplumb/homebrew-tap): Homebrew formula for macOS and Linux.
- [soundplumb/scoop-bucket](https://github.com/soundplumb/scoop-bucket): Scoop bucket for Windows.

## Free Trial (Local CLI)

Evaluate locally with no license key required:

```sh
# Windows (Scoop)
scoop bucket add soundplumb https://github.com/soundplumb/scoop-bucket
scoop install soundplumb

# macOS and Linux (Homebrew)
brew install soundplumb/tap/soundplumb

# macOS and Linux (SHA-256 verified shell installer)
curl -fsSL https://soundplumb.mellowdata.net/install.sh | sh
```

## Pricing

| Plan | Price | Scope & Includes |
| --- | --- | --- |
| Free Trial | `$0` | Local evaluation, aggregate counts, full bank duplicate/reclaim totals, top 5 unreferenced events, top 3 broken refs |
| Indie | `$79` one-time | 1 developer, local desktop only (no CI), full HTML/CSV reports, reversible `.js` quarantine and rollback scripts, 2 activations, 1-year updates + perpetual offline fallback |
| Studio + CI | `$249/yr` | 1 active Unity + FMOD repository, headless `--ci`, JSON, SARIF, GitHub check annotations and Step Summary, `--baseline`, shared offline CI token, updates while active |
| Agency | `$499/yr` | Unlimited client repositories, up to 25 team activations, shared offline CI tokens, updates while active |

## Support and Security

Email `hello@mellowdata.net` for support, activation resets, or private security reports. See [SECURITY.md](https://github.com/soundplumb/.github/blob/main/SECURITY.md) for the offline security model.

## Legal Notice

SoundPlumb is an unofficial third-party tool and is not affiliated with, endorsed by, or sponsored by Firelight Technologies Pty Ltd or Unity Technologies. FMOD and FMOD Studio are trademarks of Firelight Technologies Pty Ltd. Unity is a trademark or registered trademark of Unity Technologies.
