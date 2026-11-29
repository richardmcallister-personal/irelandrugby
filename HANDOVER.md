# Ireland rugby: handover (2 Nov 2026)

## State
Live: home, five team pages, tables, match pages with scorers, players, player pages, Ireland selection by province, scorers, head to head, history, shirts. Noindex, not announced.
Team sheets since 2020 are collecting newest first. Scorers: 521 of 625 matches add up (2 Nov 2026), and the file is a snapshot until `tools/build_scorers.py` is rerun on Richard's Mac. Shirts: 160 chosen from 259 photos.

## Next task
None in progress. A weekly scheduled task refreshes scorers and re-checks provincial fixtures (needs Richard's Mac on, with the desktop app open). Richard still to decide on the shirt photo rights before launch.

## Open items
- Fixtures need re-checking against the teams' sites (`tools/fixtures_src.txt`), and Ireland's Six Nations 2027 games added if the feed lacks them.
- Venue names for Leinster's Champions Cup home games are blank until confirmed.
- connacht.png, leinster.png and ulster.png in Richard's folder are white only, so they sit on team-colour tiles.
- Ground photos not collected. Shirts page uses retailer photos with source links: no permission obtained, decide before launch.
- Paid plan before live scores. Missing scorers: mostly 2020-22 URC and European matches and Ireland tours.
- `_site-export.tgz` left in Richard's asset folder can be deleted.

## Feed test results (live data, 2 Nov 2026, Highlightly free plan)
- No future URC or European fixtures in the feed: only finished matches. Ireland's upcoming Tests are listed.
Sample: 12 finished matches opened (11 provincial, 1 Ireland), plus match lists, one table and one highlight.
- Free plan reports "All data available with current plan"; no route tested was blocked.
- Fixtures and scores: all five teams, URC, Champions Cup, Six Nations, Nations Championship, Tests. Lists go back to autumn 2020.
- Team sheets: 10 of 12 full or nearly so. The 2 empty were the newest matches (30 and 31 Oct), so they may fill in late; not confirmed.
- Two sheets were a player short (14 starters; once 14 + 7). Handle gaps.
- Positions in the sample are only Forward or Back, so the shirt number has to carry the real position.
- Venue and referee were empty on every 2026-27 match opened; present on 2025-26 matches and the Ireland match.
- No scorers or events in match detail, and the docs list no route for them.
- Tables: wins, draws, losses, points, points for and against. No bonus-point or try columns.
- Highlights: official YouTube embeds seen (IrishRugby TV), with match links.
- Team logos: null for all four provinces and some others (e.g. Glasgow), present for Ireland. Team crests must come from our own files.

## Competitions (7 Nov 2026)
- Titles section renamed Competitions. 143 entries: 132 championship seasons (1883-2026), 10 World Cups, the 2020 Autumn Nations Cup. Won ones highlighted in gold, with filters (Won, Grand Slams, Triple Crowns, World Cups, each championship era, wooden spoons).
- Each competition page: table, Ireland's record and scorers, a card per Ireland match (scorers, Ireland team, line-up diagram when Commons has one), other results; World Cups add the final and knockout results.
- Each World Cup final has its own page (`/final/?y=`): both teams, scorers, both line-ups, facts, road to the final.
- The World Cup page links every year and every final.
- Gaps: Wikipedia has no team lists or scorers for many seasons before about 1990; 1885 has no match details.
- Team pages (7 Nov 2026): 57 teams from the tables and old championships and World Cups. Squads, grounds and links come from Wikipedia and Wikidata, so they can lag behind; rebuild after transfer windows. Coach left blank where the infobox was unclear (Bristol, Exeter).
- The five Irish team sections now carry the same details: official links (taken from each team's own website), grounds, coach, captain, squad.
- Province pages (7 Nov 2026): next match, latest 3 results and next 3 fixtures up top; tables, all results, all fixtures, squad, ground details and kits in collapsible sections (open ones remembered per browser). Results merge `/api/history`, because the `data` store was missing some of this season's results (all of Leinster's on 7 Nov). Worth finding why the cron's recent window drops them; the home page still reads `data` only.
- My calendar (11 Nov 2026): `/calendar/` page and `/cal/<teams>.ics` feed. Subscribe buttons for Apple (webcal), Google and Outlook, plus copy link. Linked from the home page's Coming up card and the section bar. Checked: valid iCalendar, no duplicate UIDs.
- Missing venues: the feed sometimes gives none. `VENUES` in `worker.js` (match id -> ground) fills them on match pages, match lists and the calendar. Added 17 Nov: Ireland v Argentina and v Fiji, both Aviva Stadium.
- Refresh stalled 19-22 Nov 2026: data stopped saving while feed calls still ran. Most likely the KV free plan's 1000 writes a day (two writes per feed call, plus page-triggered retries). Fixed 22 Nov: call counts are kept in memory and written once per run, page-triggered refreshes are limited to one per half hour, and failures are recorded. `/api/status` shows last refresh, today's calls and the last run's error; `/api/status?run=1` runs a refresh only when the data is over 6 hours old.
- `tools/build_scorers.py` now sends a plain client name to Wikipedia (no email address).
- Open: shirt photo rights before launch; delete `_site-export.tgz`, `_titles-export.tgz`, `_comps-export.tgz` from the assets folder.

## Own photographs (29 Nov 2026)
- Match pages show a "From the stands" strip when `public/data/photos.json` has the match id (four across on desktop, sideways swipe on phones). Files: `public/img/photos/<name>.webp` (1200 on the long side) and `<name>-s.webp` (480), location data stripped. Same pattern as manutd.wiki.
- First set: Ireland 43-15 Fiji, 14 Nov 2026 (id 45308875), eight photos. Richard named the players in the captions (Prendergast, Baloucoune, Beirne); never name players from faces.
- Source: his Mac's Photos library (no album; by date). Originals exported with AppleScript to Pictures/Claude outputs/match-photo-review/originals-fiji and converted there with ImageMagick. Contact sheets of all 111 photos from the night are in that folder (sheet_Fiji_2026_1/2).
