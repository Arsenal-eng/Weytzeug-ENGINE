# Weytzeug Chess Engine

**Product version: BETA v0.5**  
**Engine core lineage: WannaChess Gambit Engine (WGE) 0.28.0**

Weytzeug is a standalone classical-chess engine project, separated from the WannaChess game interface. This repository is a frozen baseline for future head-to-head testing against newer WannaChess engine builds.

## Included

- Legal chess position handling and move generation, including castling, en passant and promotion.
- Iterative-deepening alpha-beta/PVS search, aspiration windows, transposition-table move ordering, killer/history heuristics, late-move reductions, guarded null-move pruning, check extensions and quiescence search.
- Static evaluation, tactical motifs, exchange analysis, calculated-sacrifice diagnostics and defensive counter-threat search.
- Weighted attacking opening repertoire for White and a 2,357-line named repertoire for Black.
- Worker interface for move review.
- Perft, special-move, game-status, material-strategy, positional-exchange and defensive-tactical regression tests.

## Files

- `engine/wge.js` — chess core and search.
- `engine/black-openings.js` — Black opening repertoire data (derived from the Lichess chess-openings dataset, CC0).
- `engine/wge-worker.js` — worker interface and move-review logic.
- `engine/perft-tests.js` — regression test suite.
- `engine/README.md` — historical WGE development notes.

## Run tests

Requires Node.js with ES modules:

```bash
npm test
```

## Basic API

```js
import { WGE } from './engine/wge.js';

const result = WGE.bestMove(WGE.startFEN, {
  depth: 5,
  timeMs: 3500,
  maxNodes: 160000
});

console.log(result);
```

The public API retains the original `WGE` namespace and internal engine version for compatibility. The standalone product release label is **BETA v0.5**.

## Baseline and limitations

This is a preserved development baseline, not a claim of grandmaster strength or a measured Elo rating. Search depth and node counts are not Elo. A meaningful strength estimate requires paired matches, color swaps, fixed time controls and a sufficiently large game sample.

The source WannaChess repository is not modified by this extraction. Future engine development in WannaChess can be compared against this baseline as a separate opponent.

## Provenance

The engine source is transferred from [WannaChess](https://github.com/Arsenal-eng/WannaChess), preserving its existing implementation and module layout. The Black opening-line data is based on [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings), released under CC0.
