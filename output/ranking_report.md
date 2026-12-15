# The Unofficial 3CB Whimsy Ranking

Data snapshot: **10,646 submissions** from **2,502 players** across **52 months with submissions** (August 2022 – December 2026). **4,537 distinct decks** were submitted. The busiest month was August 2025 with 367 submissions.

## How the ranking works

Each row in the source data is a player-month submission of a three-card deck. For every submission I count how many earlier-month submissions used the exact same three-card list. A deck that had never appeared before earns the most base novelty; a deck that had already been submitted many times earns little. Win rate then scales the result.

- **Deck whimsy.** Before the win-rate adjustment, a solo novel deck is worth `1.0`. A joint novel deck is worth `1.5` in total, split equally among everyone who submitted that deck in its first month. A later submission is worth `1 / (prior_uses + current_month_submissions)`, where `prior_uses` counts submissions of the same deck in strictly earlier months and `current_month_submissions` includes the submission itself.
- **Functional-deck reward.** Decks with at least a 50% win rate keep their full novelty. Below 50%, novelty is scaled by `win_rate / 0.5`: a 40% deck keeps 80%, and a 20% deck keeps 40%. This adjusted novelty is the individual score used by every view because there's a difference between being whimsical and being just bad.
- **Monthly timeline.** From a player's first submission month through the latest data month, every month is one observation. A month with no submission from the player scores `0`; months before the first submission are excluded.
- **Main whimsy score.** The primary score is the 12-month weighted total over those monthly observations: `sum(w_m * monthly_score_m)`, where `w_m = 0.5 ** (months_ago / 12)` and `monthly_score_m` is the month's win-rate-adjusted novelty or 0. It is a descriptive total, not a confidence-adjusted estimate.
- **Career total.** The unweighted `sum(monthly_score_m)` uses the same monthly window and is kept as a secondary view for long-run contribution.
- Players need at least **2 submissions** to be ranked. That leaves **1,428 qualified players** out of 2,502.

## Whimsy ranking (12-month half-life, missed months = 0, top 25)

The primary ranking scores each player on a monthly timeline. A month with no submission from the player is a zero, so gaps and inactivity reduce the score; months before the first submission are excluded.

| Rank | Player | 12-month whimsy | Career whimsy | Submissions | Months | Missed | Novel decks | Solo novel decks | Monthly avg | Avg prior uses |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Meriadoctor | 8.092 | 16.753 | 29 | 31 | 2 | 17 | 14 | 0.540 | 5.138 |
| 2 | SuperYahoo | 8.013 | 17.691 | 31 | 31 | 1 | 17 | 16 | 0.571 | 2.032 |
| 3 | Sea-Kay | 7.578 | 20.964 | 43 | 43 | 0 | 21 | 12 | 0.488 | 2.395 |
| 4 | Izzle42 | 7.552 | 12.689 | 21 | 21 | 0 | 13 | 10 | 0.604 | 0.905 |
| 5 | Storm Crow Go | 7.307 | 9.989 | 13 | 13 | 0 | 13 | 13 | 0.768 | 0.000 |
| 6 | ChesseTheWasp | 6.775 | 18.029 | 32 | 40 | 9 | 17 | 17 | 0.451 | 1.125 |
| 7 | Fractal | 6.688 | 10.171 | 20 | 20 | 0 | 11 | 7 | 0.509 | 3.250 |
| 8 | Lucassis | 6.510 | 15.327 | 23 | 28 | 5 | 16 | 13 | 0.547 | 0.739 |
| 9 | oozoq | 6.500 | 10.231 | 28 | 28 | 0 | 10 | 6 | 0.365 | 6.214 |
| 10 | shamu | 6.390 | 8.986 | 13 | 13 | 0 | 10 | 8 | 0.691 | 0.769 |
| 11 | Oophies | 6.285 | 8.423 | 11 | 11 | 0 | 10 | 8 | 0.766 | 1.000 |
| 12 | Qvaak | 6.210 | 16.683 | 36 | 37 | 1 | 21 | 16 | 0.451 | 3.333 |
| 13 | Ploop102 | 6.166 | 10.666 | 26 | 26 | 0 | 10 | 7 | 0.410 | 4.115 |
| 14 | N | 6.079 | 8.308 | 16 | 17 | 1 | 11 | 10 | 0.489 | 2.000 |
| 15 | Dryad of the Cycle | 6.056 | 12.165 | 22 | 24 | 2 | 14 | 12 | 0.507 | 0.591 |
| 16 | possibility-storm | 5.817 | 8.058 | 11 | 11 | 0 | 11 | 9 | 0.733 | 0.000 |
| 17 | Cyrcle | 5.803 | 11.435 | 26 | 31 | 5 | 13 | 11 | 0.369 | 6.654 |
| 18 | armygamelover | 5.787 | 10.667 | 24 | 24 | 0 | 9 | 8 | 0.444 | 5.458 |
| 19 | yumyum36 | 5.650 | 17.460 | 32 | 42 | 10 | 20 | 15 | 0.416 | 1.875 |
| 20 | KruzhoK | 5.631 | 12.419 | 31 | 36 | 5 | 10 | 9 | 0.345 | 4.387 |
| 21 | RandomPachi | 5.629 | 9.623 | 22 | 22 | 0 | 10 | 5 | 0.437 | 4.273 |
| 22 | Beanslinger2 | 5.629 | 10.738 | 21 | 22 | 1 | 10 | 7 | 0.488 | 2.714 |
| 23 | JoMo | 5.501 | 8.317 | 14 | 16 | 2 | 10 | 9 | 0.520 | 0.429 |
| 24 | Proxymulacrum | 5.483 | 8.900 | 11 | 27 | 16 | 10 | 9 | 0.330 | 0.545 |
| 25 | ThePrimalPrime | 5.399 | 10.219 | 14 | 42 | 28 | 14 | 14 | 0.243 | 0.000 |

## Career total (unweighted, top 15)

This is the all-time view over the same monthly window: every month counts equally, and missed months are zeros. It rewards early pioneers and long careers; the 12-month whimsy is the main ranking.

| Rank | Player | Career whimsy | 12-month whimsy | Submissions | Months | Missed | Novel decks | Solo novel decks | Monthly avg |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Sea-Kay | 20.964 | 7.578 | 43 | 43 | 0 | 21 | 12 | 0.488 |
| 2 | ChesseTheWasp | 18.029 | 6.775 | 32 | 40 | 9 | 17 | 17 | 0.451 |
| 3 | SuperYahoo | 17.691 | 8.013 | 31 | 31 | 1 | 17 | 16 | 0.571 |
| 4 | yumyum36 | 17.460 | 5.650 | 32 | 42 | 10 | 20 | 15 | 0.416 |
| 5 | AurebeshX | 17.267 | 2.543 | 22 | 52 | 30 | 19 | 16 | 0.332 |
| 6 | Meriadoctor | 16.753 | 8.092 | 29 | 31 | 2 | 17 | 14 | 0.540 |
| 7 | Qvaak | 16.683 | 6.210 | 36 | 37 | 1 | 21 | 16 | 0.451 |
| 8 | Telph | 15.412 | 4.907 | 32 | 41 | 9 | 14 | 13 | 0.376 |
| 9 | Lucassis | 15.327 | 6.510 | 23 | 28 | 5 | 16 | 13 | 0.547 |
| 10 | Ikorn | 14.376 | 4.427 | 41 | 41 | 0 | 12 | 5 | 0.351 |
| 11 | Xenon | 13.812 | 5.318 | 25 | 32 | 7 | 15 | 13 | 0.432 |
| 12 | cerel | 13.764 | 3.967 | 36 | 39 | 3 | 15 | 15 | 0.353 |
| 13 | Epsilon>0 | 13.617 | 4.993 | 35 | 35 | 0 | 11 | 8 | 0.389 |
| 14 | SubNova42 | 13.599 | 2.577 | 25 | 42 | 17 | 16 | 8 | 0.324 |
| 15 | Tarvis | 13.484 | 1.271 | 19 | 52 | 33 | 15 | 13 | 0.259 |

## Highest monthly whimsy average (top 10, minimum 2 submissions)

This view ranks by average monthly whimsy from first submission through the latest data month, with missed months as 0. It favors short, dense records; the 12-month whimsy remains the main ranking.

| Rank | Player | Monthly avg | Months | Missed | Submissions | Novel decks | Solo novel decks | 12-month whimsy |
|---|---|---|---|---|---|---|---|---|
| 1 | tottein | 0.907 | 2 | 0 | 2 | 2 | 2 | 1.769 |
| 2 | Wraith of Wrath | 0.897 | 3 | 0 | 3 | 3 | 3 | 2.543 |
| 3 | the_meh_dev | 0.774 | 4 | 0 | 4 | 3 | 3 | 2.830 |
| 4 | Storm Crow Go | 0.768 | 13 | 0 | 13 | 13 | 13 | 7.307 |
| 5 | Oophies | 0.766 | 11 | 0 | 11 | 10 | 8 | 6.285 |
| 6 | Vegeta | 0.744 | 9 | 0 | 9 | 7 | 7 | 5.374 |
| 7 | SpaceDragon00 | 0.734 | 7 | 0 | 7 | 6 | 6 | 4.420 |
| 8 | possibility-storm | 0.733 | 11 | 0 | 11 | 11 | 9 | 5.817 |
| 9 | I'm_Bad_at_Chess | 0.729 | 7 | 1 | 6 | 6 | 6 | 4.204 |
| 10 | Belarius | 0.716 | 2 | 0 | 2 | 2 | 2 | 1.376 |

## What the missed-month rule changes

The zero rule separates sustained participation from sparse hit-and-run records. Long gaps add zeros to the main weighted total, while the rate view can still reward a player's active months. The rate view is the purest expression of the zero rule, but it favors short records: a player with only a few perfect months can top the rate table while ranking much lower on the weighted total. The main ranking deliberately rewards a longer record of novel submissions.

## Submission threshold sensitivity

Scores are unchanged by the threshold; the threshold only changes who is eligible to appear. The current cutoff is 2 submissions, which leaves 1,428 ranked players. Lowering it to 1 would admit 1,074 one-submission players, whose scores are not evidence of a repeatable whimsy record.

| Threshold | Ranked players | Top 3 |
|---|---:|---|
| None (1+) | 2,502 | Meriadoctor (8.09); SuperYahoo (8.01); Sea-Kay (7.58) |
| >= 2 | 1,428 | Meriadoctor (8.09); SuperYahoo (8.01); Sea-Kay (7.58) |
| >= 3 | 1,013 | Meriadoctor (8.09); SuperYahoo (8.01); Sea-Kay (7.58) |
| >= 5 | 619 | Meriadoctor (8.09); SuperYahoo (8.01); Sea-Kay (7.58) |
| >= 10 | 288 | Meriadoctor (8.09); SuperYahoo (8.01); Sea-Kay (7.58) |

Across these thresholds the top 10 is unchanged. The practical effect is mostly on the size and noise of the mid-table: 1,074 players have exactly one submission, and their scores are not evidence of a repeatable whimsy record.


## Most-submitted decks (top 10)

For context, these are the decks that spread most widely. The first submitter(s) listed below were the earliest players to use the deck.

| Deck | First month | Submissions | Unique players | First submitter(s) |
|---|---|---|---|---|
| Chancellor of the Forge / Foil / Island | 2023-08 | 76 | 69 | aw |
| Daze / Island / Sleep-Cursed Faerie | 2023-11 | 75 | 67 | SnailOnSpeed; may |
| Island / Sea's Claim / Sleep-Cursed Faerie | 2024-03 | 75 | 58 | aanginer |
| Assassin's Trophy / Golgari Rot Farm / Treetop Village | 2023-12 | 68 | 56 | Jays3Cards |
| Alpine Moon / Hammerheim / Heartfire Hero | 2024-08 | 68 | 50 | Alvi; BOXOJOE; Nightcap; Trinity; Yum |
| Dark Ritual / Swamp / Unstoppable Slasher | 2024-10 | 68 | 46 | Cephalopod; Daggtex; Googy-Ham; Jimothy; OmneAurumNon +7 more |
| Chancellor of the Forge / Dwarven Hold / Fury | 2023-06 | 56 | 44 | Semarlow |
| Dreadhorde Invasion / Peat Bog / Smallpox | 2023-02 | 51 | 30 | platform |
| Barren Glory / Lotus Bloom / Lotus Bloom | 2023-12 | 48 | 33 | Rubber Ducko |
| Mana Crypt / Phyrexian Dreadnought / The Mycosynth Gardens | 2023-12 | 46 | 32 | Aethus |

## Methodology details

1. **Unit of analysis.** A submission is one player's deck in one league-month. The workbook's `Decklist` field identifies the three cards; I normalize whitespace, lowercase the names, and sort the cards so that ordering and capitalization cannot create false novelty.
2. **Prior uses.** Submissions are grouped by normalized deck and month. `prior_uses` is the number of rows for the same deck in earlier months. Same-month submissions do not count as prior uses, following the brief's wording.
3. **Per-deck novelty.** A solo novel deck is worth 1.0. A joint novel deck is worth 1.5 in total, split equally among the k players who submitted it that month. A later submission is worth `1 / (prior_uses + current_month_submissions)`: for example, 0.5 after one earlier-month use if submitted alone that month, or 0.1 if nine other players also submit it that month. Before the win-rate adjustment, this keeps the best single-submission score at 1.0, gives joint discoverers a modest bonus, and prevents later copies from being worth more than a joint novel deck. Decks with at least a 50% win rate then keep the full value; below 50%, it is multiplied by `win_rate / 0.5`. This adjusted value is the submission's novelty score.
4. **Monthly player aggregation.** For each player, the timeline runs from their first submission month through the latest data month. A month with a submission has that submission's win-rate-adjusted novelty; a month without one has novelty 0. Months before the first submission are excluded. Each month gets `w = 0.5 ** (months_ago / 12)`. The main score is the weighted total `sum(w * monthly_score)`. The career whimsy is the unweighted `sum(monthly_score)`. Mean whimsy is the unweighted average of `monthly_score` over the same window, including missed months as zero. All views are descriptive; no uncertainty penalty is applied.
5. **Tie-breakers.** Ties are broken by solo novel deck count, total novel deck count, weighted monthly average, submission count, then username. The career view uses the unweighted monthly average; the rate view uses monthly average first.
6. **League tier.** Each player's tier is the first word of their most recent league group. It reflects where the player is now, not their most frequent group or a whimsy-based promotion.

## Caveats and design choices

- **Exact deck identity.** Two decks that differ by even one card are treated as different decks. This matches the brief's 'that deck' wording, but it means small card substitutions count as whimsy.
- **Same-month co-discovery.** If several players submit the same new deck in the same month, the joint novel deck's 1.5 total credit is split equally rather than given in full to each player. Solo novel decks remain worth 1.0, so a solo novel deck is still the best single-submission score. Only 6.7% of decks had more than one submitter in their first month.
- **Missed months.** The monthly window uses the months in which the league had submissions. A league month with no submission from the player is a zero, so inactivity is penalized. Months before the first submission are excluded; the workbook does not show league membership before that first submission.
- **Recency choice.** The 12-month half-life is a deliberate current-form choice. The career view is unweighted and favors early pioneers because the card pool was smaller.
- **Total, not a rate.** The score is a recency-weighted total, not a monthly average and not a confidence-adjusted estimate. It rewards sustained novel output; the rate view is available separately.
- **All leagues included.** Novice, Aspirant, Contender, and Exemplar submissions are pooled. The `current_group` column in the player CSV gives each player's most recent league group.
- **No legality filter.** Decks are scored as submitted. Cards that were banned later are not removed retroactively.

## Files

- `output/player_innovation_ranking.csv` — one row per player, with ranks and all supporting metrics.
- `output/submissions_scored.csv` — one row per submission, with prior-use counts and novelty weights.
- `output/decks.csv` — one row per distinct deck, with first appearance, reuse counts, and first submitter(s).
- `output/monthly_summary.csv` — submissions, unique decks, and novel share by month.
- `output/top_innovators.png` and `output/top_career_innovators.png` — charts.

At the deck level, 4,537 decks first appeared across 5,243 first-month submissions (49.2% of all submissions). Of those, 4,232 were solo novel decks. Total novel-deck credit is 3,783: 1.0 for each solo novel deck and 1.5 for each joint novel deck in total. The median submission had 1 prior use.
