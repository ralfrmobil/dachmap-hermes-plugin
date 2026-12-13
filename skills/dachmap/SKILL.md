---
name: dachmap
description: Use the DACHmap MCP tools to find places, plan cycling, hiking, road-bike or driving routes with distance, ascent and estimated duration, check terrain elevation and line of sight, and return clickable DACHmap links. Best coverage in Germany, Austria, Switzerland and Liechtenstein.
license: MIT
---

# DACHmap

DACHmap (https://www.dachmap.de) provides four read-only map tools through
its public MCP server. They are available as `mcp__dachmap__<tool>`.

| Tool | Use it for |
|---|---|
| `search_place` | Geocode a place, address, summit or landmark. Returns coordinates and a map link. |
| `plan_route` | Route between places or coordinates, optionally via up to 10 waypoints. Returns distance, ascent, estimated duration, surface and way-type mix and a map link with elevation profile. |
| `check_elevation_and_sightline` | Terrain elevation at a coordinate, or optical line of sight to a second coordinate up to 150 km away. |
| `build_map_link` | Build a validated DACHmap deep link (search, view, route, 3d) without running a query. |

The tool descriptions and messages from the server are in German. Answer the
user in their own language and translate the results.

## Places

- Call `search_place` when a name is ambiguous or coordinates are needed.
  Pass `near` as `"lat,lon"` when the user means a specific region, so that
  places with the same name nearby are preferred.
- If the search returns no match, say so. Never invent coordinates.

## Routes

- Choose the profile from what the user wants to do: `trekking` for general
  cycling, `fastbike` or `rennrad` for road bikes, `hiking-mountain` for
  hiking and walking, `car-fast` for driving, `direct` for a straight line.
  Keep the mode of travel the user chose. If a route fails, offer stages,
  intermediate stops or a different start point with the same profile, not
  another mode of travel.
- Round trip: set `from` and `to` to the same place and pass the stops in
  order as `waypoints` (at most 10). Plan the outward and return leg as one
  route with one map link, not as two calls.
- To compare variants, call `plan_route` once per candidate and compare
  distance, ascent, duration and `overlapAnalysis` (how much of the route is
  ridden or walked twice).
- `walkingSpeedKmh` adjusts the estimated duration for hiking profiles. Use
  it when the user states their pace.
- `avoidRoadClasses` only checks the result. It reports sections on the listed
  road classes in `roadExposure`, but it does not change the route. Tell the
  user plainly when the route uses a road class they wanted to avoid.
- The response counts bridges and tunnels. When `bridgeDataAvailable` is null,
  the profile carries no bridge data, so do not report zero bridges.
- Durations are estimates. Label them as estimated.
- Waypoints may be at most 600 km apart (straight line).

## Elevation and line of sight

- Elevation comes from the SRTM/Copernicus grid. Report it in metres as the
  terrain value at that point.
- Line of sight takes earth curvature, observer height (`observerHeightM`,
  default 1.7 m) and target height into account. If the server reports a gap
  in the terrain data, the result is undetermined. Do not claim that the
  target is visible or hidden.

## Links

- Always give the user the DACHmap link from the tool result as a clickable
  link. It opens the place, the route with its elevation profile or the 3D
  view on https://www.dachmap.de.
- Use `build_map_link` only to create links. It does not check whether a place
  or route exists.

## Limits

- The tools are read-only. There is no account, no stored data and no way to
  change or delete anything on DACHmap.
- Place names, addresses and coordinates from each call are sent to
  www.dachmap.de. See https://www.dachmap.de/datenschutz.html.
