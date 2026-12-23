# Flowstate for macOS

[Flowstate](https://github.com/keegan-sucks/flowstate-macos) is an archived menu bar Pomodoro timer with an optional `spotify_player` soundtrack. This tap still points to the archived Mac release.

```bash
brew install --cask keegan-sucks/tap/flowstate
```

It's ad-hoc signed, so on first launch either right-click → Open, or:

```bash
xattr -dr com.apple.quarantine "/Applications/Flowstate.app"
```
