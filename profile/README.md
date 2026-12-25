<img src="https://raw.githubusercontent.com/ttymap/.github/main/profile/logo.png" width="128" alt="The ttymap logo: Pangaea drawn in green dots on a globe of blue dots">

# ttymap

The world in your terminal. Pan it, tilt it into 3D, fly over it, and script all of it in Lua.

- [ttymap](https://github.com/Kohei-Wada/ttymap): the map itself
- [Bundled plugins](https://github.com/Kohei-Wada/ttymap/blob/main/docs/plugins.md): flight, aircraft, satellites, earthquakes and more
- [ttymap-hello](https://github.com/ttymap/ttymap-hello): a tiny example plugin to start your own from

## Plugins to add

- [ttymap-cars](https://github.com/ttymap/ttymap-cars): a red coupe, a wedge, a kei truck, a city bus and a formula car to drive through the streets and over the bridges
- [ttymap-creatures](https://github.com/ttymap/ttymap-creatures): a dragon, whales, a wyvern and a phoenix to fly with, and a dragon to ride
- [ttymap-demos](https://github.com/ttymap/ttymap-demos): scripted scenes for the 3D view
- [ttymap-directions](https://github.com/ttymap/ttymap-directions): a route by car, bicycle, on foot or by train and bus, its turns, and a flight along it

Declare the ones you want in `~/.config/ttymap/init.lua`; ttymap fetches them on the next start:

```lua
require("ttymap.pack").setup({
    "ttymap/ttymap-cars",
    "ttymap/ttymap-creatures",
    "ttymap/ttymap-demos",
    "ttymap/ttymap-directions",
})
```

---

The logo is Pangaea, 250 million years ago, before there were countries. It is redrawn in dots from the PALEOMAP reconstruction by C. R. Scotese ([PALEOMAP PaleoAtlas for GPlates](https://zenodo.org/records/10596610), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), through the [GPlates Web Service](https://gwsdoc.gplates.org/).
