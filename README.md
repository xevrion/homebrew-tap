# xevrion's Homebrew tap

The official Homebrew tap for [HatchZip](https://hatchzip.dev) and [kennel](https://getkennel.dev).

## HatchZip

Extracts huge archives in place, without needing room for both the archive and its contents.

```sh
brew install xevrion/tap/hatchzip          # the command line tool, macOS and Linux
brew install --cask xevrion/tap/hatchzip   # the desktop app, macOS
```

Install one or the other: both put `hatchzip` on your PATH.

The formulas are generated from [`packaging/homebrew`](https://github.com/xevrion/hatchzip/tree/main/packaging/homebrew) in the main repository for each release. Report problems at [xevrion/hatchzip](https://github.com/xevrion/hatchzip/issues).

## kennel

Every coding agent you run in one window: named tabs for Claude Code, Codex and your shells, resumed after every restart.

```sh
brew install --cask xevrion/tap/kennel   # the desktop app, macOS (Apple silicon and Intel)
brew install xevrion/tap/kennel          # Linux x86_64
```

kennel isn't notarized by Apple yet, so the cask clears macOS's quarantine mark on the app it installed, after Homebrew has checked the download's SHA-256.

The cask and formula come from [`desktop/packaging/homebrew`](https://github.com/xevrion/kennel/tree/main/desktop/packaging/homebrew) in the main repository for each release. Report problems at [xevrion/kennel](https://github.com/xevrion/kennel/issues).
