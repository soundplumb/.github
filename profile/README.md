# SoundPlumb by Mellow Data

SoundPlumb reads your Unity and FMOD Studio files straight from disk so you can find broken sound links, duplicate audio across banks, and preload memory traps without opening Unity or using a build server license.

Visit [https://soundplumb.mellowdata.net](https://soundplumb.mellowdata.net) for full documentation, download checksums, and licensing.

## Repositories

- [soundplumb/soundplumb](https://github.com/soundplumb/soundplumb): prebuilt CLI releases, checksums (`SHA256SUMS.txt`), and quickstart notes.
- [soundplumb/fmod-audit-action](https://github.com/soundplumb/fmod-audit-action): GitHub Action (`@v1`) with inline pull request comments on private repositories without GitHub Advanced Security.
- [soundplumb/unity-bridge](https://github.com/soundplumb/unity-bridge): optional MIT playtest coverage logger for Unity (`dev.soundplumb.unity-bridge`).
- [soundplumb/homebrew-tap](https://github.com/soundplumb/homebrew-tap): Homebrew formula for macOS and Linux.
- [soundplumb/scoop-bucket](https://github.com/soundplumb/scoop-bucket): Scoop bucket for Windows.

## Try it in 6 lines on Linux CI

You can run SoundPlumb on `ubuntu-latest` with no Windows SmartScreen warning and no Unity license:

```yaml
- name: SoundPlumb FMOD Audit
  uses: soundplumb/fmod-audit-action@v1
  with:
    repo: .
  env:
    SOUNDPLUMB_LICENSE_KEY: ${{ secrets.SOUNDPLUMB_LICENSE_KEY }}
```

## Support and Security

Write to `hello@mellowdata.net` for support, license resets, or security reports.

## Legal Notice

SoundPlumb is an unofficial third-party tool and is not affiliated with, endorsed by, or sponsored by Firelight Technologies Pty Ltd or Unity Technologies. FMOD and FMOD Studio are trademarks of Firelight Technologies Pty Ltd. Unity is a trademark or registered trademark of Unity Technologies.
