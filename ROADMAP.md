# Roadmap

Planned work for Maxithlon UI+. Items are grouped by milestone, roughly in priority order. The scope rule never changes: UI+ only changes **presentation**. It does not submit forms, automate actions or work around game rules.

Pages already redesigned: **Athletes list** (roster dashboard), **athlete page**, **market search results**, **finances**, **last transactions**, **home**, **league table**, **league charts**, **calendars** and **competition search** **coaches**, **training results**, **academy athletes**, **relays**, **athlete development**, **training** and **stadium**. Every other page gets the theme, colors, icons, collapsible intro, footer and right column styles so far.

## Done

- **1.2:** parsing that works with any site language; UI translated (English, Portuguese).
- **1.3:** athlete page redesign (profile, skills, radar, rankings and notes cards); top bar icons on a single row; buttons and page tabs without the legacy borders and shadows.
- **1.4:** shared design-system components; legacy colors mapped to the theme; right column forms and coach plan; athlete page details (empty tiles, full club names, interested clubs badge, SVG event pictograms); collapsible page intros; new footer; responsive layout; checked on youth, own and other clubs' athletes and athletes on the market.
- **1.5:** market search results dashboard (price per MAXID, time left, fit with your roster, saved views, CSV); legacy data tables (market statistics, transfers) as cards.
- **1.6:** finances dashboard (income vs expenses per period, category breakdown, week-over-week changes) and last transactions dashboard (daily chart, categories, filterable table).
- **1.7:** UI in Italian, Spanish, French and German; settings panel (theme, accent, density, modules); notice and clean fallback when a panel fails; roster Form colors explained (red low, green top); checked with the game in English (roster, athlete radar, market, finances, transactions, icons, palette).
- **1.8:** home page dashboard; collapsible and icon-only left menu; messages and account pages restyled.
- **1.9:** league table dashboard (national and youth); season and league calendars; your athletes and club highlighted in results and rankings; moments of glory and honours board.
- **1.10:** league charts redrawn in the theme; competition search as a filter bar; athlete radar average in any site language.
- **1.11:** coaches as cards per group, with their load, skills against the group average, coverage and their athletes.
- **1.12:** training results dashboard; academy athletes with the roster panel; relays as team cards; the site's newer pages (staff) at full width.
- **1.13:** athlete development as a skill history chart; athlete comparison (radar overlay) and a training overview on the Athletes list.
- **1.14:** roster history: skill changes since an earlier visit on the Athletes list.
- **1.15:** keyboard shortcuts (`g` + letter, `?` for the list).
- **1.16:** training page with a summary, the coaches' plans, plan totals and unsaved rows.
- **1.17:** stadium facilities as tiles.

## 1.7 — Robustness and languages (left over)

- [x] **Injured athlete page**: checked in 1.17.1 (the injury shows in the profile card); another club's athlete no longer gets an empty box in the right column.
- [x] **Athlete radar with the game in English**: only the roster average was missing (it was stored by group name); fixed in 1.10.

## 1.8 — Home and navigation

- [x] **Home page redesign**: club summary as tiles, next competitions with a live countdown, news and status messages as cards.
- [x] **Sidebar**: collapsible sections and an icon-only mode.
- [x] **Messages** restyled (lists, empty state, send form and editor).
- [x] **Settings / user pages** restyled (user details, options, password, symbol, profile).
- [ ] **Messages with content**: check unread rows and the conversation view once there are messages (still empty in 1.17.1). The site has since added a search form, drafts and trash: their buttons and date fields follow the theme since 1.17.1.

## 1.9 — League and competitions

- [x] League table (`/varie/dettagli_serie.php`, and the youth championship) that is easier to read: your club highlighted, promotion/relegation zones, form.
- [x] Season and league calendars in a compact view.
- [x] Results and rankings pages with your athletes highlighted.
- [x] "Moments of glory" and honours board restyled (records already had the generic table style).
- [x] **League charts** (`grafici_serie.php`) redrawn as themed SVG in 1.10.
- [ ] **League statistics** (`statistiche_serie.php`): fine while empty; check again once athletes have competed this season (still empty in 1.17.1).
- [x] **Competitions list** (`lista_prossima.php`): the search form as a compact filter bar (1.10).

## 1.11–1.13 — Club pages

- [x] **Coaches**: cards per group with load, skills against the group average, coverage and assigned athletes (1.11).
- [x] **Training page** (`allenamento_new.php`): the per-athlete coach and training plan form, restyled without changing what it sends (1.16).
- [x] **Relays** as team cards (1.12).
- [x] **Staff**: the site redesigned this page itself; UI+ only fixes its width, top bar and title (1.12).
- [x] **Stadium**: facilities as tiles (1.17).
- [x] **Youth academy** athletes list with the roster panel (1.12); the youth championship has the league dashboard since 1.9.
- [x] **Training results** (`lista_sviluppo.php`) as a dashboard (1.12).
- [ ] **Weekly tests** (`lista_test_atleti.php`): already readable with the generic style and the site's sparklines; revisit if needed.

## 1.13 — Athlete insights

- [x] Skill history chart from the athlete development page (`atleta_sviluppo.php`): the page is a log of changes, drawn as one step line per skill.
- [x] Side-by-side comparison of up to 4 athletes on the Athletes list (radar overlay and a skill table).
- [x] Training overview on the Athletes list: who trains this week, coach coverage per group, athletes at risk of losing fans.

## Later / ideas

- [x] Local snapshots of the roster (localStorage) to show skill changes between visits (1.14).
- [x] Keyboard shortcuts beyond the palette (e.g. `g a` for Athletes, `g m` for Market) (1.15).
- [x] Market: athlete transfer history and bid history pages checked in 1.17.1: the athlete subpages share the modern header with chevrons; the bid history (one of the site's newer pages) gets themed buttons.
- [x] Publish on [Greasy Fork](https://greasyfork.org/scripts/606889-maxithlon-ui).
- [ ] Publish on OpenUserJS.
- [ ] Optional data from the game beyond the open page: see "Next: to analyse" below (the official Maxi-XML API, not page scraping).

## Next: to analyse

Notes from a first look (2026-11-30), to be discussed in detail before any work starts.

### Pages that still only get the generic style

- [ ] **Main team list** (`lista_atleti_main.php`): the same 8 tables as the Athletes list (18 columns), without the roster panel yet. Probably just a matter of enabling the roster module on this page, with its own saved filters.
- [ ] **Training camps** (`atleti_retiro.php`): one table per group with coach, age, form, MAXID and training cost. Idea: cards per group, total cost, filters.
- [ ] **Sponsors / contracts** (`contratti.php`): fans and income per athlete. Idea: totals, sort by income, highlight the best and worst contracts.
- [ ] **Team ranking** (`athletes_ranking_team.php`): our athletes in the rankings by group, with season/category filters. Idea: highlight top positions, best athlete per event.
- [ ] **Weekly tests** (`lista_test_atleti.php`): 12 tables (one per group, events as columns, average and a sparkline). Idea: per-athlete trend against the group average.
- [ ] Still to survey: club page, general rankings, competition results, "Create a meeting", records, search, bookmarks, notepad, Maxitrainer.
- Note: the main team's "Details", "Entries", "Results" and "Invitations" tabs (`lista_atleti_altro.php`, `lista_prossime_atleti.php`, `lista_gare_atleti.php`, `lista_inviti_atleti.php`) returned an empty document when opened directly; check them by clicking through the tabs.

### Game rules on scripts

The rules in the game manual (`/guida.php`, section 1.1) forbid managing other teams, sharing logins, help between players, insults, spam, politics/religion, exploiting bugs, stealing or sabotaging site content, getting information not obtained from the site, and fraud. They say nothing about userscripts, extensions or automated requests; situations not covered are left to the Staff's judgement. UI+ as it is (presentation only, nothing sent) is not affected.

### Official Maxi-XML API

The game has an official XML API, with its own federation ("Maxi-XML Developer", official, run by the game staff) and a "Documentation" thread.

- Base address `https://www.maxithlon.com/maxi-xml/`, after `login.php` with the username and a **security code** (set in Settings → Change password; it is not the account password). Errors come back in an `<error>` tag.
- Files: `world`, `calendar`, `team`, `athlete`, `athletes`, `coach`, `coaches`, `weeklytest`, `competition`, `event`, `league`, `performance`, `spread`, `market`, `rss`, `settings`, `trades`, `arena`, `relay`, `relays`, `relayperformance`, `relayweeklytest`, `youthleague` (`.php`).
- The documentation mentions no request limits or terms of use; the federation also has a bugs thread and a recent changes thread (Nov 2026) worth reading first.

Questions to settle before using it:
- [ ] Read the "Documentation", "XMLs bugs" and "MAXI-XML changes available" threads in full; ask the staff whether a public userscript may call the API.
- [ ] Security code: entered by each user in the UI+ settings and kept in their browser only; never sent anywhere but the game.
- [ ] Server load: requests only when the user asks for something, one at a time, cached (e.g. a day per file).
- [ ] Update the project rule ("presentation only, no requests") to allow the Maxi-XML API under those conditions.
- Ideas it would enable: weekly tests of the whole roster in one view with their trend; transfer history next to market results; athlete details without opening each page.

## Contributing

Ideas and bug reports are welcome in [issues](https://github.com/luismiguelopes/maxithlon-ui/issues). For new UI languages, add a block to the `I18N` object in `maxithlon-ui.user.js`; missing keys fall back to English.
