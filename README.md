# DACHmap for Hermes Agent

Hermes Agent plugin for [DACHmap](https://www.dachmap.de): place search,
route planning with elevation profile, terrain elevation and line of sight,
and interactive map links. Coverage is best in Germany, Austria, Switzerland
and Liechtenstein.

The plugin is a configuration-only [Agent Plugins v1](https://agent-plugins.org/specification)
package:

- `mcp.json` connects Hermes to the public DACHmap MCP server
  `https://www.dachmap.de/mcp` (Streamable HTTP, no account or API key).
- `skills/dachmap/SKILL.md` explains to the agent how to use the four tools.

It contains no Python code, no hooks and no executables.

## Install

```bash
hermes plugins install ralfrmobil/dachmap-hermes-plugin --enable
```

Start a new session afterwards. The tools appear as `mcp__dachmap__search_place`,
`mcp__dachmap__plan_route`, `mcp__dachmap__check_elevation_and_sightline` and
`mcp__dachmap__build_map_link`.

Without the plugin you can connect the server directly:

```bash
hermes mcp add dachmap --url https://www.dachmap.de/mcp
hermes mcp test dachmap
```

Answer `n` when Hermes asks whether the server requires authentication.

## Tools

| Tool | Purpose |
|---|---|
| `search_place` | Find a place, address, summit or landmark and get coordinates and a map link. |
| `plan_route` | Cycling, hiking, road-bike, driving or straight-line route with up to 10 waypoints, distance, ascent, estimated duration, surface and road-class overview and a map link with elevation profile. |
| `check_elevation_and_sightline` | Terrain elevation at a coordinate and optical line of sight up to 150 km. |
| `build_map_link` | Validated DACHmap deep link for search, view, route or 3D terrain. |

All tools are read-only.

## Example prompts

- "Plan a hike from Kochel am See to the Herzogstand and back via the Heimgarten, at 4 km/h."
- "Plan a road-bike loop from Regensburg via Kelheim and Riedenburg."
- "Is the Zugspitze visible from the Wendelstein summit?"
- "Show the Zugspitze in 3D on DACHmap."

## Disclosure

- Network: every tool call sends its parameters (place names, addresses,
  coordinates, route options) over HTTPS to `www.dachmap.de`. Nothing else is
  contacted.
- No credentials, no telemetry, no files written, no shell commands, no
  background processes.
- Privacy policy: https://www.dachmap.de/datenschutz.html
- Terms of use: https://www.dachmap.de/nutzungsbedingungen.html

## Support

https://www.dachmap.de/support.html

## License

MIT for the files in this repository. The DACHmap service itself is not part
of this repository.
