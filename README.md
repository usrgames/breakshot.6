# breakshot

The releases of breakshot, eight-ball pool for the terminal from [usr.games](https://usr.games): a match for two on one keyboard or online, a match against the computer, or practice alone. Its page is [usr.games/breakshot](https://usr.games/breakshot), where it also plays in the browser.

This repository holds what a player downloads, and none of the game's source.

## Install

With [tty1](https://usr.games/tty1), the usr.games launcher:

```
tty1 install breakshot
```

Or by hand, from the [latest release](https://github.com/usrgames/breakshot.6/releases/latest): take the archive for your system, `breakshot_OS_ARCH.tar.gz` (`darwin` or `linux`, `arm64` or `amd64`, or `windows`, `amd64` only), with `manifest.json` and `manifest.json.sig`. Check them as [KEYS.md](https://github.com/usrgames/usr.games/blob/main/KEYS.md#check-a-release-by-hand) says, then unpack the archive and run `./breakshot`.

It needs a terminal that shows true color, 80 columns by 24 rows or more.

## How to play

The manual page holds the rules, the keys, and how a match online is made: `tty1 man breakshot`. It comes in the archive too, as `breakshot.6`.

## Report a fault

[Open an issue](https://github.com/usrgames/breakshot.6/issues/new) here. Say what you did, what happened, which terminal you use, and what `breakshot -version` prints.

## License

You may download breakshot, install it and play it, free of charge; [LICENSE](LICENSE) is the whole of what it allows. [NOTICES](NOTICES) holds the licences of Go and of the modules the game is built from.
