# IMD PICKS · Stage 1 statistics specialist

**Pregame research snapshot · 2026-12-06, 20:51–20:55 UTC.** All source links below were checked in this window unless an earlier source timestamp is given. All listed event times are scheduled starts.

**Overall verdict · NO BET on all seven events.** The candidate lines are statistical forecasts for common market types. For every candidate, decimal odds = **not observed**, sportsbook = **not observed**, quote UTC = **not observed**, quote URL = **not observed**, implied probability = unavailable and EV = unavailable. Availability at the exact line is unverified. HIGH PROBABILITY requires p ≥ 65% and EV ≥ +1%. BEST VALUE requires p ≥ 40% and EV ≥ +3%. Both require a matching, verified quote. The primary designation also weighs market breadth, so an alternative at a softer line can have a higher hit probability. Confidence rates the evidence and stability of the forecast. Risk reflects the chance of loss and sensitivity to the assumptions. Neither establishes value.

**Statistical ranking, strongest first** · **2** Ottawa +1.5, **4** Anaheim team over 2.5, **3** Edmonton moneyline, **5** Buffalo–Seattle over 5.5, **7** Dallas +6.5, **6** Houston +3.5, **1** Nashville–St. Louis under 6.5. Ranked by the lower end of the primary forecast's modeled range. Overall risk is **high** for using the slate as a betting card. Several primary estimates move toward a coin flip under plausible assumptions, and shifting a line by even half a goal or point can change which final scores win.

**Parlays.** No parlay is proposed. Edmonton −1.5 implies an Edmonton moneyline win. Anaheim's team over shares its goals with the game over, and St. Louis's team under shares its goals with the game under. Multiplying marginal probabilities ignores these dependencies and compounds model error even across separate games. A parlay requires a joint estimate and a separately verified executable quote from one book.

### Pre-odds model and settlement

- **Season form and shrinkage.** I fit team scoring and conceding effects jointly against all opponents, with a league intercept and common venue effect set to zero at neutral sites. Each team effect has a ridge penalty toward the league baseline, equivalent to 10 NHL or 6 NFL zero-effect observations with unit-weight games. The sensitivity ranges repeat each scenario at half, base and double the penalty. The supplied settled record has limited, selected samples and a truncated final category. I applied no blanket probability uplift and used none of the record as game evidence.
- **NHL inputs and distribution.** The 475 finals cover September 29 through the December 5 local slate, with the latest game starting December 6 at 03:00 UTC. The league regression intercept was 3.07 goals per team and the fitted home-away scoring gap was 0.06. I removed the winning goal from OT and shootout finals before fitting regulation scores, then enumerated independent Poisson goal counts. On a simulated regulation tie I add one goal to either side with equal probability for full-game settlement. This approximation misses team-specific OT strength, empty-net tactics and dependence between scores. Inputs are consecutive seven-day schedule responses from September 29 to December 1. [First NHL schedule response](https://api-web.nhle.com/v1/schedule/2026-09-29) · [Last NHL results response](https://api-web.nhle.com/v1/schedule/2026-12-01) · [Official event slate](https://api-web.nhle.com/v1/schedule/2026-12-06) · [ESPN NHL fixture IDs](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/scoreboard?dates=20261206)
- **NFL inputs and distribution.** I used 179 finals from Weeks 1–12, holding Week 13 out entirely. The league regression intercept was 23.06 points per team and the fitted home-away scoring gap was 0.28. I used normal margin and total distributions centered on the predicted full-game scores. Leave-one-week-out prediction errors set the margin and total spreads at 12.22 and 14.31 points, respectively. This estimates dispersion across the sample and only approximates NFL key numbers such as three and seven. Use the same ESPN results endpoint for weeks 1 through 12 by changing the week parameter. [ESPN Week 1 scores](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=1&dates=2026) · [ESPN Week 12 scores](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=12&dates=2026) · [ESPN Week 13 fixtures](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=13&dates=2026)
- **Reading the forecasts.** All estimates are unconditional full-win probabilities for a completed game at the stated line. Ranges are sensitivity bounds over the tested scenarios and shrinkage settings, with no statistical coverage guarantee. Score shifts below are analyst assumptions in away/home order relative to the fitted means. They are stress tests for personnel, rest or conditions and use no estimated player coefficients.
- **Settlement.** Candidates use full-game markets including OT, with one shootout goal credited to the NHL winner for totals and puck lines. Under that definition, half-point/half-goal lines and the two-way NHL winner have zero half-win, push and half-loss probabilities for completed games. Loss probability is 1 − p. Operator-specific listing scope, OT treatment, team-total rules and void rules must match before pricing. Published rules establish the general convention. [DraftKings hockey rules](https://sportsbook.draftkings.com/es/help/sport-rules/hockey) · [DraftKings football rules](https://sportsbook.draftkings.com/help/sport-rules/football?intendedSiteExp=US-OR-SA)

## 1. Nashville Predators vs St. Louis Blues

**NHL · 2026-12-06 22:00 UTC · ESPN ID 401892872 · NO BET**

- **Primary · Game under 6.5 · p 57% [48–65%] · LOW confidence · High risk.** The opponent-adjusted fit projects 5.89 regulation goals combined, with Nashville conceding 0.34 fewer goals per game than a league-average team against the same opposition. Changes in both creases can erase the under lean.
- **Alternative · St. Louis team under 3.5 · p 64% [57–70%] · MODERATE confidence · Medium risk.** The Blues project to 2.90 regulation goals against Nashville's defense. Nashville's second game in two days and a likely switch from Juuse Saros could raise that mean.

**Confirmed:** Nashville played Columbus the previous day, while St. Louis last played Chicago on Friday local time. **Expected:** Justus Annunen after Saros, with Joel Hofer projected for St. Louis. **Unknown:** Final starters and Pavel Buchnevich's availability. [NHL scores and schedule](https://api-web.nhle.com/v1/schedule/2026-12-01) · [NHL matchup and lineups](https://www.nhl.com/news/nashville-predators-st-louis-blues-game-preview-december-6-2026) · [Daily Faceoff starter tracker](https://www.dailyfaceoff.com/starting-goalies/2026-12-06)

**Sensitivity:** At the fitted 2.99–2.90, primary/alternative are 57%/64%. Stronger netminding (−0.25/−0.20 goals) gives 65%/69%. Weaker netminding and a fresher St. Louis attack (+0.25/+0.30) give 49%/58%.

## 2. Ottawa Senators vs Montreal Canadiens

**NHL · 2026-12-07 00:00 UTC · ESPN ID 401892873 · NO BET**

- **Primary · Ottawa +1.5 puck line · p 77% [73–79%] · MODERATE confidence · Medium risk.** Ottawa retains a small projected scoring edge even after allowing for weaker goaltending than its season average. Montreal's defensive lineup and Ottawa's road back-to-back are the largest remaining sources of error for a one-goal cushion.
- **Alternative · Game under 6.5 · p 58% [48–65%] · LOW confidence · High risk.** The regulation mean remains below six goals after adjusting the season fit for the planned goalie rotation. A poor night for either projected starter can bring the under close to a coin flip.

**Confirmed:** Both played Saturday local time, Ullmark did not travel, and Montreal's Dobes start was reported confirmed at 16:10 UTC. **Expected:** Samuel Ersson for Ottawa, with Jackson Parsons recalled as backup. **Unknown:** Montreal's final defense pairs, with Mike Matheson and Kaiden Guhle among the players who skated and the coach citing game-time decisions. [NHL matchup and lineups](https://www.nhl.com/news/ottawa-senators-montreal-canadiens-game-preview-december-6-2026) · [Daily Faceoff starter tracker](https://www.dailyfaceoff.com/starting-goalies/2026-12-06)

**Sensitivity:** The fitted 2.85–2.57 becomes 3.05–2.82 after a +0.20/+0.25 goalie adjustment, giving 77%/58% in primary/alternative order. A smaller rotation penalty (+0.05/+0.05) gives 78%/63%. Weaker saves with more deterioration at Ottawa's end (+0.35/+0.55) give 74%/50%.

## 3. Edmonton Oilers vs Chicago Blackhawks

**NHL · 2026-12-07 00:00 UTC · ESPN ID 401892874 · NO BET**

- **Primary · Edmonton two-way moneyline · p 72% [62–80%] · MODERATE confidence · Medium risk.** Edmonton's season fit projects a 1.27-goal regulation advantage before lineup adjustments, and Chicago is missing Connor Bedard and Patrick Kane. Edmonton's own forward absences and scoring variance leave a meaningful upset path.
- **Alternative · Edmonton −1.5 puck line · p 48% [37–58%] · LOW confidence · High risk.** Chicago's adjusted defense concedes 0.41 goals above baseline per game, giving Edmonton a plausible route to a multi-goal win. A one-goal win loses this candidate, and the model approximates late empty-net situations.

**Confirmed:** NHL.com lists Bedard and Kane injured, reports Zach Hyman on injured reserve and says Spencer Knight starts. Daily Faceoff reported Devon Levi confirmed at 17:46 UTC. **Expected:** The published forward combinations. **Unknown:** How replacement forwards and Chicago's defense perform in their revised roles. [NHL matchup and lineups](https://www.nhl.com/news/edmonton-oilers-chicago-blackhawks-game-preview-december-6-2026) · [Daily Faceoff starter tracker](https://www.dailyfaceoff.com/starting-goalies/2026-12-06)

**Sensitivity:** From 3.75–2.48, an allowance for absences on both sides (−0.10/−0.25) gives 72%/48% in primary/alternative order. A strong Knight game and a smaller Chicago attack penalty (−0.35/−0.05) give 65%/41%. A larger Chicago attack penalty with Edmonton converting more (+0.10/−0.50) gives 78%/55%.

## 4. Winnipeg Jets vs Anaheim Ducks

**NHL · 2026-12-07 01:00 UTC · ESPN ID 401892875 · NO BET**

- **Primary · Anaheim team over 2.5 · p 72% [65–77%] · MODERATE confidence · Medium risk.** Anaheim's opponent-adjusted attack adds 0.48 goals per game over league baseline, and Winnipeg travels from a game in Vegas the previous night. Stuart Skinner starts after resting Saturday, which could blunt the effect of Winnipeg's short turnaround.
- **Alternative · Game over 6.5 · p 60% [50–67%] · LOW confidence · High risk.** Anaheim's adjusted defense allows 0.54 more goals per game than baseline, giving Winnipeg a route to contribute to the total. A tired Winnipeg attack or better-than-modeled goaltending brings this close to even.

**Confirmed:** Winnipeg lost 3–2 in Vegas Saturday local time, Anaheim last played Friday, and NHL.com reports Skinner will start. **Expected:** Lukas Dostal is listed first for Anaheim. **Unknown:** Anaheim's final starter and whether Winnipeg's short turnaround shows up more on offense or defense. [NHL matchup and lineups](https://www.nhl.com/news/winnipeg-jets-anaheim-ducks-game-preview-december-6-2026) · [NHL recent scores](https://api-web.nhle.com/v1/schedule/2026-12-01)

**Sensitivity:** From 3.58–3.56, the central back-to-back adjustment (−0.20/+0.10) gives 72%/60% in primary/alternative order. Winnipeg's offense slowing with a strong Skinner game (−0.35/−0.25) gives 66%/53%. A larger cost to Winnipeg's defense (−0.10/+0.35) gives 76%/65%.

## 5. Buffalo Sabres vs Seattle Kraken

**NHL · 2026-12-07 01:00 UTC · ESPN ID 401892876 · NO BET**

- **Primary · Game over 5.5 · p 64% [58–71%] · MODERATE confidence · Medium risk.** Both teams' adjusted goals allowed exceed league baseline, and the regulation fit is 6.63 combined goals before lineup adjustments. Seattle's depleted forward group and an uncertain goalie matchup keep the lower end of the range below 60%.
- **Alternative · Buffalo team over 2.5 · p 69% [60–74%] · MODERATE confidence · Medium risk.** Buffalo projects to 3.37 regulation goals against a Seattle defense allowing 0.31 goals above baseline after opponent adjustment. A stronger outing in Seattle's crease would cut into the chance of three Buffalo goals.

**Confirmed:** Buffalo beat Vancouver 6–4 and Seattle lost 7–4 to Anaheim on Friday local time. Buffalo defenseman Mattias Samuelsson is out, and NHL.com lists Seattle's Jared McCann, Bobby McMann and Philipp Grubauer as injured. **Expected:** NHL.com's projected lineups list Ukko-Pekka Luukkonen first for Buffalo and Nikke Kokko first for Seattle. **Unknown:** Daily Faceoff had Joey Daccord unconfirmed, so treat Seattle's starter and its forward/defense split as open. [NHL matchup and lineups](https://www.nhl.com/news/buffalo-sabres-seattle-kraken-game-preview-december-6-2026) · [Seattle team preview](https://www.nhl.com/kraken/news/buffalo-sabres-vs-seattle-kraken-game-preview-projected-lines-120626) · [Daily Faceoff starter tracker](https://www.dailyfaceoff.com/starting-goalies/2026-12-06)

**Sensitivity:** From 3.37–3.26, the central injury and goalie allowance (+0.05/−0.10) gives 64%/69% in primary/alternative order. Stronger Seattle saves with its offense still slightly limited (−0.30/−0.05) give 60%/62%. Weaker Seattle saves and more scoring against Buffalo's depleted defense (+0.30/+0.05) give 70%/73%.

## 6. Houston Texans vs Pittsburgh Steelers

**NFL · 2026-12-07 01:20 UTC · ESPN ID 401873107 · NO BET**

- **Primary · Houston +3.5 spread · p 63% [50–70%] · LOW confidence · High risk.** The opponent-adjusted baseline has Pittsburgh ahead by only 0.21 points, and Houston can lose by a field goal and cover. Pittsburgh's quarterback change and differing weather exposure can shift this thin margin materially.
- **Alternative · Game under 45.5 · p 57% [55–69%] · LOW confidence · High risk.** The adjusted baseline totals 43.65 points and pregame weather reports project rain and gusts. Short fields or defensive scores could offset weaker passing or kicking.

**Confirmed:** Pittsburgh identifies Mason Rudolph as its starter, Houston ruled Danielle Hunter out, and C.J. Stroud practiced fully Friday. **Expected:** Rain and gusts are forecast at Acrisure Stadium. **Unknown:** Final actives among questionable pass catchers on both sides, on-field wind at kickoff and Pittsburgh's offensive level with Rudolph. [NFL game center](https://www.nfl.com/games/texans-at-steelers-2026-reg-13) · [Steelers quarterback update](https://www.steelers.com/news/chart-the-course) · [Official injury report](https://www.steelers.com/news/week-13-injury-report-texans) · [Pregame weather report, 16:16 UTC](https://sports.yahoo.com/nfl/articles/steelers-vs-texans-weather-forecast-161657266.html)

**Sensitivity:** From 21.72–21.93, a modest Pittsburgh transition discount (0/−0.75) gives 63%/57% in primary/alternative order. A better Rudolph outing while Houston struggles (−2/+1.25) gives 50%/57%. A tougher Pittsburgh passing environment with Houston close to its baseline (+0.50/−2.75) gives 70%/61%. A low-scoring weather stress on both offenses (−2/−2.75) gives 63%/68%.

## 7. Dallas Cowboys vs Seattle Seahawks

**NFL · 2026-12-08 01:15 UTC · ESPN ID 401873108 · NO BET**

- **Primary · Dallas +6.5 spread · p 62% [52–65%] · LOW confidence · High risk.** The season fit favors Seattle by 2.70 points, with Dallas's adjusted offense helping it stay inside a touchdown. The Cowboys concede 4.74 points above baseline on opponent adjustment, so Seattle could widen the margin if Dallas loses drives.
- **Alternative · Game over 47.5 · p 54% [46–71%] · LOW confidence · High risk.** Dallas's league-adjusted attack adds 4.92 points per game, and the baseline projects 50.96 points before accounting for offensive-line absences. Seattle's offensive line and its defense's ability to suppress Dallas create a wide total range.

**Confirmed:** Dallas last played Thanksgiving and Seattle last played November 29, providing Dallas three additional days between games. Seattle ruled out guard Anthony Bradford, tackle Abraham Lucas and defensive tackle Jarran Reed, and Dallas ruled out guard T.J. Bass and tight end Jake Ferguson. **Expected:** Dallas coach Brian Schottenheimer sounded optimistic earlier in the week about guard Tyler Booker, who remains questionable. **Unknown:** Booker's final status, each team's offensive-line configuration and kickoff conditions. [NFL game center](https://www.nfl.com/games/cowboys-at-seahawks-2026-reg-13?tab=preview) · [Week 12 scores](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=12&dates=2026) · [Seattle official injury report](https://www.seahawks.com/news/week-13-injury-report-seahawks-vs-cowboys) · [Dallas official team updates](https://www.dallascowboys.com/news/updates-december-2026)

**Sensitivity:** From 24.13–26.83, a modest offensive-line penalty for each team (−1/−1) gives 62%/54% in primary/alternative order. Limited offensive-line play or a slower game (−3/−1) gives 56%/48%. A more explosive Seattle attack with Dallas near baseline (+0.50/+3) gives 54%/69%.

## Agent

**Role:** Stage 1 statistics specialist. **Model:** Codex (GPT-6), with local Python calculations using public scores. One specialist performed this work. **Gaps:** Exact line availability, prices and operator-specific settlement remain open for price verification. Pending goalie confirmations, final NFL actives and kickoff conditions can move the estimates. The NHL distribution has no out-of-sample calibration here, and the NFL error check measures dispersion rather than candidate-specific calibration.
