# Kalshi Program Example Notes

This is not the full Kalshi `program.md`. It captures example substitutions that
show how the generic template becomes repo-specific.

## Product success condition

The program is complete when a user can run an end-to-end research workflow from
natural-language intent to an artifact-backed recommendation.

## Product CLI

`ktp` is the product CLI. It should expose research, discovery, backtesting,
paper trading, reports, and related platform diagnostics.

Factory automation must not be exposed as `ktp factory`. Repository-process
checks belong in scripts, GitHub Actions, or the harness.

## Initial playable workflow

```text
user intent
  -> candidate market discovery
  -> approved research universe
  -> dataset manifest
  -> market analysis
  -> strategy specs
  -> strategy implementation
  -> deterministic backtest
  -> critic review
  -> paper-trading plan or report
  -> promotion recommendation
```

## Initial acceptance command

```bash
uv run ktp research "What are strategies to invest in the World Cup?"
```

## Benchmark distinction

KXBTC15M is an evaluation benchmark, not the implementation source. The platform
must not copy benchmark-specific code, contracts, or shortcuts.

## Program law

Move fast in research. Move carefully near money.

Vibes open the door. Tests get the keys.

Build weird powerful machines, then bolt them to the floor.
