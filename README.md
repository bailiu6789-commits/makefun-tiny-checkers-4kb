# Tiny Checkers 4KB — Dual-Perspective Pair-NNUE (H16 SWAR)

A <=4,096-byte standard-library Python checkers engine for `tiny-checkers-01-run-20261201`.

## Architecture
- **Board**: 36-bit ghost-square bitboard with single-pass compulsory-capture & multi-jump generation.
- **Eval**: Gen-3 EGTB-distilled Dual-Perspective Pair-NNUE (`120 -> 16x2` SCReLU, 4 phase buckets, 4-chunk SWAR accumulator, unrolled inner loop).
- **Search**: Deterministic node-budgeted iterative deepening, PVS, aspiration windows, TT, RFP, FP, IIR, 2-level LMR, killer/history ordering, SmartID stability stop, and dynamic contempt.
- **Zero model calls, zero wall-clock reads, 100% deterministic replay.**
