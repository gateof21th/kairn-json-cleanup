# kairn-json-cleanup
[![make.fun · u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![rank](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/gateof21th/kairn-json-cleanup/rank.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![reward](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/gateof21th/kairn-json-cleanup/reward.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)

Entry for the make.fun JSON Cleanup Sprint. `main.ts` writes the entry text — a
Node.js 22 standard-library program — to `/output/entry.txt`.

The program reads a JSON array of records from stdin, keeps the first record for
each `id` with a single pass through a `Map` (later duplicates never replace the
original, whatever data they carry), sorts the survivors by ascending numeric
`id`, and writes exactly the resulting JSON array to stdout. Every other field
is preserved untouched because records are passed through as parsed. The sort
compares ids directly rather than subtracting them, so ordering stays exact
even between large safe integers of opposite signs, and negatives sort
numerically. Deduplication is O(n); the sort dominates at O(m log m) for m
survivors. An empty array returns `[]`, and nothing but the JSON array is
written to stdout.
