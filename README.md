# GeoServer Tile Caching Architecture Study

Customer-facing architecture brief and animated diagrams explaining the caching strategy for the GeoServer + PostGIS stack as a replacement for ArcGIS Enterprise.

## Documents

| File | Description |
|------|-------------|
| [architecture-brief.md](architecture-brief.md) | Full architecture document with caching strategy, cost analysis, and performance characteristics |

## Interactive Diagrams

Open any `.html` file directly in a browser. No build step required.

| Diagram | Description |
|---------|-------------|
| [01 - System Architecture](diagrams/01-system-architecture.html) | Six-component stack with animated data flow: Browser, nginx, Tile Cache, Redis, GeoServer, PostGIS |
| [02 - Request Flow](diagrams/02-request-flow.html) | Three-lane swimlane showing HIT, MISS, and BYPASS cache paths with timing |
| [03 - Tile Pyramid](diagrams/03-tile-pyramid.html) | WMTS tile grid quantization concept -- why tile pyramids are cache-perfect |
| [04 - Cost Comparison](diagrams/04-cost-comparison.html) | ArcGIS Enterprise vs GeoServer + PostGIS annual cost breakdown |
| [05 - Performance Comparison](diagrams/05-performance-comparison.html) | Cached vs uncached latency bands with 40-160x speedup callout |

## Design System

All diagrams use a consistent dark theme:

- Background: `#0f1117`
- Surface: `#1a1d27`
- Text: `#e0e0e6`
- ArcGIS (amber): `#f59e0b`
- GeoServer (emerald): `#10b981`
- Cache/Redis (red): `#ef4444`
- Accent (indigo): `#6366f1`
- Fonts: JetBrains Mono (labels), IBM Plex Sans (body)
