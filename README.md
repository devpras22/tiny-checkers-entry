# Tiny Checkers Engine

A deterministic 32-bit bitboard English draughts engine in <= 4 KB of standard-library Python 3.13 (`main.py`).

## Features
- Parallel 32-bit bitboard move and multi-jump generation.
- Iterative deepening with deterministic node budgets, PVS, aspiration windows, lazy TT-move-first, IIR, killer/history-aware LMR, single-reply and pre-crowning extensions, RFP/FP, capture quiescence, countermove/history ordering, and collision-free persistent TT.
- Texel-tuned tapered 4-byte lookup tables with back-rank formations, phalanx support, king mobility, opponent capture threats, unstoppable passers, endgame chasing, double-corner defense, and 40-ply auto-draw awareness.
