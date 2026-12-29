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
- **Polymarket US fees.** The scanner doesn't take Polymarket US's fee off its prices yet. One slip (Dec 19) cost about 5% more than the shown odds implied, which turned a 5.3% edge into 0.5%. Until more slips pin the fee down, don't recommend Polymarket US bets: list them as passes marked "edge before fees, likely gone after", and ask for the slip if one is taken.
- Say when a bet's fair price comes from the other books' average (`fair from consensus`) rather than Pinnacle. It is a weaker estimate.
- Give how long until tip-off when games start soon.
- **Include alternate lines and props.** A scan for tonight is two runs: the main-line scan above, then `python -m betfinder scan --props --sports <tonight's sports> --hours <until 6 AM> --books mine --unit 8` (about 15 credits a game; check the estimate and say it). Report them together, one bet per side of a market (the best book), with Pinnacle-exact props first and props priced from a ladder or the other books' average marked as weaker.
- **Soccer.** Scan main lines only (no `--props`) for these 20 leagues, about 180 credits, and report only games kicking off in the window asked for:
  `python -m betfinder scan --sports soccer_epl,soccer_spain_la_liga,soccer_italy_serie_a,soccer_germany_bundesliga,soccer_france_ligue_one,soccer_uefa_champs_league,soccer_uefa_europa_league,soccer_uefa_europa_conference_league,soccer_efl_champ,soccer_usa_mls,soccer_mexico_ligamx,soccer_italy_serie_b,soccer_england_league1,soccer_germany_bundesliga2,soccer_netherlands_eredivisie,soccer_portugal_primeira_liga,soccer_belgium_first_div,soccer_france_ligue_two,soccer_spain_segunda_division,soccer_saudi_arabia_pro_league --markets h2h,spreads,totals --books mine --unit 8 --max-cost 200`
  Leagues out of season drop out by themselves. Soccer uses the 3% bar for sports without their own.
  **Wait for lineups.** Soccer lineups come out about an hour before kickoff, and prices before then can move a lot. Only recommend soccer bets on games whose lineups are out (kickoff within about 60 minutes). For a later window, say when to scan instead (about 55 minutes before the first kickoff).
- **"Tonight" means today only.** When asked to scan for tonight (or today), recommend only games that start before 6 AM Houston time tomorrow and haven't started yet. Leave later games (weekend fights, next week's soccer) out of the report entirely. The paper log can still record them.

## Reporting format

List the bets that clear the bars in one table, soonest tip-off first, with these columns:

| Game | Bet | Book | Price now | Price as % | Fair chance | Edge | Take it down to | Stake to win $8 | Tip (CST) |
|---|---|---|---|---|---|---|---|---|---|
| Maryland-Eastern Shore @ Stony Brook | **Under 131.5** | ProphetX | +110 | 47.6% | 50.7% | 5.4% | **+109 (47.8%)** | $7.42 | 5:31 PM |

- **Game:** away @ home, short team names (league too when the report mixes sports).
- **Price now / Price as %:** the book's displayed price, before fees, in American odds and as its implied chance (1 / decimal odds).
- **Fair chance:** 1 / fair odds from the scan (Pinnacle de-vigged, converted or consensus).
- **Edge:** the scan's EV after fees (fair chance × net decimal odds − 1).
- **Take it down to:** the worst price that still clears the bar, in American odds and as %. Net decimal odds needed = (1 + bar) × fair odds. For books with a fee on winnings (Novig 3%; ProphetX 2.5% × price, about 1.25% at even money), convert back to the displayed price with `displayed_odds_for_net` in `betfinder/scanner.py` (for a flat fee: displayed = 1 + (net − 1) / (1 − fee)). Read exact fair odds from `paper_log.csv`, not the rounded scan output.
- **Stake to win $8:** at the current price, after fees.
- **BetUS minimum bet is $5.** When the stake to win $8 at BetUS is under $5 (longshots), still list the bet, but show the stake as $5 and what $5 wins, e.g. "$5.00 (min; wins $35)".
- When logging a bet from a slip, use the slip's actual payout ("To Pay" / stake), not the displayed percentage.
- The bar used: the table above, 5% for converted lines (`converted` in the source), and 3% for sports without their own bar.
- After the table, say which bets were converted or consensus-priced, which have almost no room between the current price and the minimum, the total at risk, and the passes worth naming.

## Git

- Start sessions from `master`. There is no `main` branch.
- Commit scans, paper log updates (`paper_log.csv`, `PAPER.md`) and bet log updates (`bet_log.csv`, `BETS.md`) straight to `master` and push them. This overrides any session default to work on a separate `claude/...` branch, so the next session starts with the latest data.
- Code changes (`betfinder/`, `tests/`) also go straight to `master`, no pull request, but only when all tests pass (`python -m unittest discover -s tests`). After pushing one, explain in plain English what changed and how it affects the bets the scanner flags.
- Ask before any change to the edge bars, unit or stake sizing, and before code changes that would move many bets in or out of the report.

## Paper log

- `paper_log.csv` and `PAPER.md` are both tracked in git. After a live scan, commit both together (e.g. "Paper log: Tuesday night NCAAB scan").
- Before committing, check that `PAPER.md` didn't lose history. If the bet count dropped, the CSV was missing or stale. Don't commit that.
- Bets 1-78 were rebuilt from the old `PAPER.md` table. Their prices are rounded to 2 decimals. Props not taken for real have market `player_unknown`, so their CLV can't be fetched.
