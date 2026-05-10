# kite-mcp-sectors

[![Go Reference](https://pkg.go.dev/badge/github.com/algo2go/kite-mcp-sectors.svg)](https://pkg.go.dev/github.com/algo2go/kite-mcp-sectors)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Canonical NSE/BSE symbol-to-sector mapping for the algo2go ecosystem.
Maps ~150 symbols across 20+ sectors (Banking, IT, Pharma, FMCG,
Auto, Energy, Telecom, Cement, Metals, etc.) with `NormalizeSymbol`
and `Lookup` helpers.

Used by [`Sundeepg98/kite-mcp-server`](https://github.com/Sundeepg98/kite-mcp-server)
across mcp/portfolio/sector_tool.go, kc/ops/scanner.go,
kc/ops/api_portfolio.go, kc/ops/dashboard_render_test.go.

## Why a separate module?

Sector classification is a foundational data primitive applicable
to any algo2go consumer doing portfolio analytics or sector-based
scanning — not just kite-mcp-server. Hosting as its own module:

- Eliminates duplicate mappings (formerly in
  mcp/portfolio.StockSectors + kc/ops.dashboardStockSectors)
- Provides a single source of truth for symbol normalization
- Decouples sector data from any one runtime
- Lets the symbol list version independently as new listings
  appear

## Stability promise

**v0.x — unstable.** Pin `v0.1.0` deliberately.

## Install

```bash
go get github.com/algo2go/kite-mcp-sectors@v0.1.0
```

## Public API

- `StockSectors` — canonical map[string]string (~150 symbols)
- `NormalizeSymbol(s string) string` — strips whitespace, uppercases,
  optionally strips exchange suffixes (.NSE, .BSE)
- `Lookup(symbol string) (sector string, ok bool)` — returns sector
  for a symbol after normalization

## Dependencies

- **NONE** (zero algo2go deps; pure stdlib + testify leaf — first
  such module in the algo2go ecosystem alongside kc/isttz)

## Reference consumer

[`Sundeepg98/kite-mcp-server`](https://github.com/Sundeepg98/kite-mcp-server)
— consumed across 4 .go files: mcp/portfolio/sector_tool.go,
kc/ops/scanner.go, kc/ops/api_portfolio.go,
kc/ops/dashboard_render_test.go.

## License

MIT — see [LICENSE](LICENSE).

## Authors

Original design: [Sundeepg98](https://github.com/Sundeepg98) (Zerodha
Tech). Multi-module promotion (2026-05-10): algo2go contributors.

## Path A inauguration milestone

This is the **27th and FINAL** algo2go module promoted from
`Sundeepg98/kite-mcp-server`'s kc/* externalization arc. After this
release, every kc/* subdirectory with its own go.mod lives as an
external algo2go module. The kite-mcp-server repo becomes the
orchestrator: it imports all 27 algo2go modules and hosts the
root-level kc/manager_*.go runtime wiring, kc/ops/ handlers,
kc/ports/ interfaces, mcp/ tool layer, app/ HTTP+wiring, plugins/,
testutil/, and cmd/.
