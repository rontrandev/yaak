# Yaak for macOS (Apple Silicon)

This is a fork of [Yaak](https://github.com/mountain-loop/yaak) for building the desktop app for Macs with Apple Silicon.

Download the DMG from this fork's releases and move Yaak to your Applications folder. The build is unsigned, so macOS may report that the app is damaged. To remove the quarantine attribute, run:

```sh
xattr -dr com.apple.quarantine /Applications/Yaak.app
```

Please submit contributions and new issues to the [original project](https://github.com/mountain-loop/yaak).
