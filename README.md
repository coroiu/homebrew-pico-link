# homebrew-pico-link

Homebrew tap for the [Pico Link](https://github.com/coroiu/pico-link) now-playing helper (macOS).

    brew tap coroiu/pico-link
    brew trust --formula coroiu/pico-link/pico-link-helper   # recent Homebrew only (see below)
    brew install pico-link-helper
    brew services start pico-link-helper

Check on it with `pico-link-helper status`. Log: `$(brew --prefix)/var/log/pico-link-helper.log`.

Recent Homebrew versions refuse to load formulae from third-party taps until you
trust them; if `brew install` says "untrusted tap", run the `brew trust` line
above (or `brew trust coroiu/pico-link` to trust the whole tap). Older versions
do not have the command and do not need it.

The helper is licensed PolyForm Noncommercial 1.0.0. Source and release notes:
https://github.com/coroiu/pico-link
