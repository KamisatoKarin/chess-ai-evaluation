# Chess AI evaluation | When a game stops early

**Documentation-only case study of a personal AI-assisted learning project.**

The project explores a chess engine that learns to play. This case study focuses on evaluation correctness rather than competitive playing strength.

**Finding.** A historical 50-game PPO evaluation against a random opponent counted four games stopped by a ply limit as draws. A ply is one player's move. A computational cutoff gives no evidence that the position was drawn.

## Architecture

A Python rules engine generates legal moves. PyTorch policy and value predictions guide move selection alongside alpha-beta search. The match runner returns an outcome and termination reason. The evaluator aggregates those records and the command-line entry point writes the report. The error is visible at the boundary between termination and scoring.

## Evidence and impact

| Accounting rule | Wins | Draws | Losses | Unfinished | Completed | Score |
|---|---:|---:|---:|---:|---:|---:|
| Saved random-opponent report | 3 | 43 | 4 | 0 separately reported | 50 counted | 0.4900 |
| Reclassify the four cutoffs | 3 | 39 | 4 | 4 | 46 | 0.4891 |

The second row is an arithmetic reconstruction. Read-only inspection of the local evaluator indicated that it separates cutoffs and divides wins plus half the draws by completed games. Completion is 92%. The score is the fraction of points among completed games, not Elo or win rate. The small score change hides a larger reporting problem. A system that stalls can appear to draw frequently. Report completion rate and termination reasons alongside score.

## Regression test plan

1. Supply a synthetic sequence of one win, one true draw, one loss and one cutoff. Expect three completed, one unfinished and a score of 0.5.
2. Supply only cutoffs. Expect zero completed games and an undefined score. Reject any report that credits half points.
3. Check that each game appears in exactly one bucket. Keep rule-based draws distinct from the move cap.

The local inventory identified 30 test methods, including a cutoff regression. No test suite or match was rerun for this case study. The historical report lacks a linked source revision, so the exact introducing change is unknown. A new paired evaluation with pinned seeds, engine settings and model identifiers would be needed to measure current playing strength.

## Personal contribution and AI assistance

I initiated this personal learning project, defined its objectives and initial ideas, used AI coding assistants to implement most of the source code, ran the program and experiments, and observed, evaluated and provided feedback on the results.

This case study demonstrates AI-assisted experimentation and evaluation, not independent implementation of the entire engine. The historical findings above were documented through an AI-assisted read-only inventory and arithmetic review.

## Provenance and limitations

The original project is local and uncommitted. Individual module authorship and source redistribution rights have not been established. Stockfish is an external engine referenced by the broader project. This documentation-only case study does not distribute engine code, model weights, training data, raw logs or third-party assets. It does not claim a measured Elo rating or reproducible benchmark. The write-up was prepared with AI assistance.

## Structured evidence
[`evidence/score-accounting.csv`](evidence/score-accounting.csv) transcribes the two aggregate rows above. In the historical row, zero unfinished means none separately reported, not that no games stopped early. The corrected row is derived arithmetic, not a rerun or a raw match log. Original engine source and tests remain excluded pending a rights and dependency review.
