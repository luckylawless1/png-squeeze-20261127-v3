# png-squeeze-01 entry v3

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/luckylawless1/png-squeeze-20261127-v3/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/luckylawless1/png-squeeze-20261127-v3/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG compressor for 1280x720 screenshots, in a single `main.ts`
(Node 22, no dependencies, no network).

How it squeezes:

1. Decodes the stored RGBA PNG to exact pixels.
2. Picks the smallest exact form: palette (by count, by luminance, or by a
   greedy nearest-neighbour walk through RGB space, with tRNS) when the image
   holds at most 256 colours, grey / grey+alpha when every pixel is grey,
   RGB / RGBA otherwise, and a tRNS key when a single transparent value
   allows dropping the alpha channel.
3. Chooses each row's filter: fixed, minimum-sum, fewest-distinct-pairs, or
   per-row brute force weighed by a zlib run over the row.
4. Writes the winner with the smaller of zlib level 9 (default and filtered
   strategies) and a bounded optimal-parse DEFLATE of its own: hash-chain
   LZ77 with lazy matching, distance tie-breaking, a run and
   same-column-one-row-up candidate, iterative Huffman cost refinement, and
   the parsed stream emitted as one dynamic or fixed Huffman block or as
   several dynamic blocks split at row boundaries, each block with its own
   Huffman tables so the tables follow the image's changing content —
   whichever emits fewer bytes. Split layouts are ranked by an exact bit
   estimate and only the best one is emitted. The optimal-parse stream is
   verified by inflating it back to the screened data before it is shipped;
   on any failure the zlib stream stands.

Deterministic: fixed search effort, no clock, no randomness, so two runs
write the same bytes. One run over the whole set, well inside the 60 s wall.
