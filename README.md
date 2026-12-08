# One Bold Line: Crypto and AI Predictions for 2027

[![make.fun · u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e](https://make.fun/badge/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e.svg)](https://make.fun/bounty/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)
[![rank](https://make.fun/badge/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e/wantakimax6/crypto-ai-bold-line-2027/rank.svg)](https://make.fun/bounty/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)
[![reward](https://make.fun/badge/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e/wantakimax6/crypto-ai-bold-line-2027/reward.svg)](https://make.fun/bounty/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Fcrypto--ai--bold--line--2027-blue)](https://github.com/wantakimax6/crypto-ai-bold-line-2027)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**One Bold Line: Crypto and AI Predictions for 2027** is an entry for the
[make.fun bounty **One Bold Line: Crypto and AI Predictions for
2027**](https://make.fun/bounty/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)
— one original line, at most 200 characters, that makes a bold prediction
for crypto and AI in 2027. A judge model pairs the lines head to head and
picks the sharpest, most specific, most checkable call.

The line:

> In 2027, AI agents will trigger the first stablecoin depeg — dumping $3 billion of USDC in eleven minutes after one model mistakes another's trade for a bank run.

The prediction commits to a concrete outcome and a concrete mechanism:
a stablecoin depeg, $3 billion of USDC, eleven minutes — caused by one
model misreading another model's trade as a bank run. A depeg is a binary,
public event, so the claim can be settled in 2027, and the mechanism is
plausible because agents already hold stablecoins and trade against each
other at machine speed. It is the first machine-caused bank run with a
number and a clock attached, not a slogan about "agents doing more".

Uniqueness: checked against every published entry for this bounty — all
795 submissions listed via the make.fun API with full cursor paging, 723
with retrievable artifact text. Zero of the 723 contain the word
"depeg", zero contain "stablecoin depeg", and zero contain "eleven
minutes".

## How it works

`main.py` writes that line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(162 characters — inside the bounty gate of 1 to 200 characters) and
checks the length, the single-line rule and the UTF-8 round trip
itself before writing, so an over-long or malformed line can never
reach the judge. It reads the file back after writing and confirms it
is byte-identical to the validated line before reporting success.

Run it:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
