# HenshinOS wallpapers

The wallpapers that HenshinOS offers in **Settings → Wallpaper & style → More wallpapers**. All of
them are rendered for HenshinOS, in two pictures, so that the clock of the lock screen can stand
between the glass and the light behind it.

| Path | What it is |
| --- | --- |
| `catalog.json` | What the store shows: names, sizes, and the SHA-256 of every pack |
| `previews/` | Small pictures for the store |
| `packs/<id>/info.json` | Name, author, and license of a pack |
| Releases | The packs themselves, one zip each |

A pack has `info.json`, `back.png` (240 x 520, 16 bits), `front.webp` (1440 x 3122, with alpha), and
`motion.mp4` if the wallpaper moves. The video ends on the picture that it begins with.

The phone loads `catalog.json` and the previews only while the store is open, and a pack only when
you ask for it. It checks the size and the SHA-256 before a pack is used.

## License

The wallpapers are © HenshinOS, under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
