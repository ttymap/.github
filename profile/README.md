<img src="https://raw.githubusercontent.com/ttymap/.github/main/profile/logo.png" width="128" alt="The ttymap logo: Pangaea drawn in green dots on a globe of blue dots">

# ttymap

The world in your terminal. Pan it, tilt it into 3D, fly over it, and script all of it in Lua. [ttymap](https://github.com/Kohei-Wada/ttymap) is the map; the plugins here are what you do on it.

## Pick one to add

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ttymap/ttymap-cars"><img src="https://raw.githubusercontent.com/ttymap/ttymap-cars/main/assets/cover.png" alt="A red coupe in a street of the 3D view"></a>
<p><b><a href="https://github.com/ttymap/ttymap-cars">ttymap-cars</a></b>: drive a red coupe, a wedge, a kei truck, a city bus or a formula car through the streets and over the bridges.</p>
<code>"ttymap/ttymap-cars",</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ttymap/ttymap-boats"><img src="https://raw.githubusercontent.com/ttymap/ttymap-boats/main/assets/cover.png" alt="A speedboat turning on Tokyo Bay, the Rainbow Bridge behind it"></a>
<p><b><a href="https://github.com/ttymap/ttymap-boats">ttymap-boats</a></b>: drive a speedboat, a jet ski or a ferry on the sea, lakes and wide rivers, and under the bridges.</p>
<code>"ttymap/ttymap-boats",</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ttymap/ttymap-creatures"><img src="https://raw.githubusercontent.com/ttymap/ttymap-creatures/main/assets/cover.png" alt="A green dragon, a whale and a phoenix over a mountain at dusk"></a>
<p><b><a href="https://github.com/ttymap/ttymap-creatures">ttymap-creatures</a></b>: dragons, whales, a phoenix, an airship and more fly beside you in 3D, and a dragon to ride.</p>
<code>"ttymap/ttymap-creatures",</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ttymap/ttymap-weather"><img src="https://raw.githubusercontent.com/ttymap/ttymap-weather/main/assets/weather.png" alt="The wind around Tokyo Bay as arrows, and the weather in Tokyo"></a>
<p><b><a href="https://github.com/ttymap/ttymap-weather">ttymap-weather</a></b>: see the wind on the map, as arrows or drifting trails, and the next twelve hours at any point, from Open-Meteo.</p>
<code>"ttymap/ttymap-weather",</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ttymap/ttymap-directions"><img src="https://raw.githubusercontent.com/ttymap/ttymap-directions/main/assets/cover.png" alt="A route drawn in magenta through Kanda and Nihonbashi in 3D"></a>
<p><b><a href="https://github.com/ttymap/ttymap-directions">ttymap-directions</a></b>: a route by car, bicycle, on foot or by train and bus, its turns, and a flight along it.</p>
<code>"ttymap/ttymap-directions",</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ttymap/ttymap-demos"><img src="https://raw.githubusercontent.com/ttymap/ttymap-demos/main/assets/cover.png" alt="An airliner over Tokyo Bay on its approach to Haneda"></a>
<p><b><a href="https://github.com/ttymap/ttymap-demos">ttymap-demos</a></b>: sit back and watch scripted scenes in 3D, the camera moving by itself.</p>
<code>"ttymap/ttymap-demos",</code>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<p><b>Add it</b> to <code>~/.config/ttymap/init.lua</code>, and ttymap fetches it on its next start:</p>

```lua
require("ttymap.pack").setup({
    "ttymap/ttymap-cars",
    "ttymap/ttymap-creatures",
})
```

<p>Every plugin, with films: <a href="https://kohei-wada.github.io/ttymap/plugins.html">the plugins page</a>.</p>
</td>
</tr>
</table>

## Already in ttymap

These come with ttymap; nothing to add.

- [ttymap-aircraft](https://github.com/ttymap/ttymap-aircraft): live aircraft from the OpenSky feed, as markers, a list, and airliners in 3D
- [ttymap-satellite](https://github.com/ttymap/ttymap-satellite): the ISS, Hubble and other satellites where they are now, as models at their height in 3D
- [ttymap-quake](https://github.com/ttymap/ttymap-quake): the past day's earthquakes from USGS
- [ttymap-wiki](https://github.com/ttymap/ttymap-wiki): Wikipedia articles near the map's center
- [ttymap-terminator](https://github.com/ttymap/ttymap-terminator): the line between day and night
- [ttymap-geo-quiz](https://github.com/ttymap/ttymap-geo-quiz): find the city before time runs out
- [ttymap-geohash](https://github.com/ttymap/ttymap-geohash): the day's [xkcd #426](https://xkcd.com/426/) point in your graticule

## Write your own

Start from [ttymap-hello](https://github.com/ttymap/ttymap-hello), a plugin of a few lines, and [Writing plugins](https://github.com/Kohei-Wada/ttymap/blob/main/docs/plugin-api.md).

Something wrong? Open an issue in the plugin's repository, or in [ttymap's](https://github.com/Kohei-Wada/ttymap/issues) when you are not sure which.

---

The logo is Pangaea, 250 million years ago, before there were countries. It is redrawn in dots from the PALEOMAP reconstruction by C. R. Scotese ([PALEOMAP PaleoAtlas for GPlates](https://zenodo.org/records/10596610), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), through the [GPlates Web Service](https://gwsdoc.gplates.org/).
