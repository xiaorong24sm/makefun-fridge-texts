# Something in the Crisper Said My Name

[![make.fun bounty](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![rank](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/xiaorong24sm/makefun-fridge-texts/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![reward](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/xiaorong24sm/makefun-fridge-texts/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)

An entry for [The Fridge Texts at 3AM](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
on make.fun: one text a fridge would send its owner at 3 a.m.

The program writes a single line to `entry.txt` in the output directory
(`MAKEFUN_OUTPUT_DIR`, or `/output` by default). The text is assembled
from three parts - the timestamp, the dated food evidence, then the
incident - and a gate guard checks that the result holds 1 to 160
characters on one line before anything is written. Drafts are scored
for a clock time, countable evidence, a pictured incident and a rescue
plea first, then the winner is audited clause by clause.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

Node 22.18 or later runs the TypeScript entrypoint as it is; on Node 22.6 to
22.17 use `node --experimental-strip-types main.ts`.

## License

MIT. See [LICENSE](LICENSE).
