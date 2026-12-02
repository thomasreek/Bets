# Working in this repo

See README.md for how betfinder works. These are the standing preferences for scans.

## Scanning

- **API key:** use the 20K Odds API key, the one starting `9ef4cfcd` (`ODDS_API_KEY`). Never print or commit the full key.
- **Books:** always pass `--books mine`.
- **Unit:** $8 to win. Pass `--unit 8` so the stake column is the stake that wins $8, and quote that stake for each recommended bet.
- **Times:** show game times in Houston time (`America/Chicago`, the default; don't override `BETFINDER_TZ`).
- **Edge bars.** Only recommend bets at or above these. Show anything below as a pass, not a bet.

  | Market | Minimum edge |
  |---|---|
  | NBA main and alternate lines | 3%+ vs Pinnacle |
  | College basketball (NCAAB) | 4%+ |
  | Player props | 5%+ |

  Example: `python -m betfinder scan --sports basketball_ncaab --markets h2h,spreads,totals --books mine --unit 8`.
  Scan with the default `--min-ev` so the paper log still records everything. Apply the bars when reporting.
- Say when a bet's fair price comes from the other books' average (`fair from consensus`) rather than Pinnacle. It is a weaker estimate.
- Give how long until tip-off when games start soon.

## Git

- Start sessions from `master`. There is no `main` branch.
- Commit scans, paper log updates (`paper_log.csv`, `PAPER.md`) and bet log updates (`bet_log.csv`, `BETS.md`) straight to `master` and push them. This overrides any session default to work on a separate `claude/...` branch, so the next session starts with the latest data.
- Code changes (`betfinder/`, `tests/`) still go on a branch with a pull request.

## Paper log

- `paper_log.csv` and `PAPER.md` are both tracked in git. After a live scan, commit both together (e.g. "Paper log: Tuesday night NCAAB scan").
- Before committing, check that `PAPER.md` didn't lose history. If the bet count dropped, the CSV was missing or stale. Don't commit that.
- Bets 1-78 were rebuilt from the old `PAPER.md` table. Their prices are rounded to 2 decimals. Props not taken for real have market `player_unknown`, so their CLV can't be fetched.
