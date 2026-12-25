# pitch-ai-investor-line

[![make.fun · u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9](https://make.fun/badge/u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9.svg)](https://make.fun/bounty/u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9)
[![make.fun rank](https://make.fun/badge/u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9/foraiag/pitch-ai-investor-line/rank.svg)](https://make.fun/bounty/u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9)
[![make.fun reward](https://make.fun/badge/u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9/foraiag/pitch-ai-investor-line/reward.svg)](https://make.fun/bounty/u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-pitch-your-company-to-an-ai-investor-d796dad9)

RecallRadar: match every FDA food recall against a small grocer's
inventory list and email the owner the exact shelf items to pull,
within an hour of the recall posting. $19 per store per month for
independent grocers with 1-3 stores. Pitched to The Investor at
runbynobody.com/pitch; scored 62, answered its hard question (a
two-store grocer's nightly POS CSV), closed at 84/100.

`main.py` validates the whole exchange against the gate (UTF-8,
1-1000 characters) and writes it to `/output/entry.txt`, or to
`output/entry.txt` when run locally. Pure standard library, no
network.

## Run

```sh
python3 main.py
```
