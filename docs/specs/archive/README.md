# Linear archive

Investment Simulator was tracked in Linear (team key `PIN`) until 2026-12-14. Open stories moved to GitHub Issues with specs in this folder, listed under [Moved to GitHub](#moved-to-github); this page also keeps a record of every story that was finished or cancelled there, so `PIN-NNN` references in commits, ADRs, CLAUDE.md and code comments still lead somewhere.

Each entry has Linear's metadata and the opening of its description. The full reasoning usually lives in the ADR it names and in the commits and pull requests that did the work: `git log --grep PIN-NNN` finds them.

69 stories: 66 done, 3 cancelled.

| Linear | Title | Labels | Status | Closed | Parent |
| --- | --- | --- | --- | --- | --- |
| [PIN-396](#pin-396) | Main window layout | Feature | Done | 2026-10-24 |  |
| [PIN-397](#pin-397) | Window management: Remember size and location | Improvement | Done | 2026-10-24 |  |
| [PIN-398](#pin-398) | Experiment: Create an experiment | Feature | Done | 2026-10-25 |  |
| [PIN-399](#pin-399) | Window management: remember document window size and location | — | Done | 2026-10-25 |  |
| [PIN-400](#pin-400) | Experiment: Purchase an investment | Feature | Done | 2026-10-25 |  |
| [PIN-401](#pin-401) | Experiment: Create limit order | Feature | Done | 2026-10-26 |  |
| [PIN-402](#pin-402) | Experiment: Get price updates via API | Feature | Done | 2026-10-26 |  |
| [PIN-403](#pin-403) | Celebration confetti when a buy or sell event occurs | Improvement | Done | 2026-10-26 |  |
| [PIN-404](#pin-404) | Experiment: Create limit buy order | Feature | Done | 2026-10-27 |  |
| [PIN-405](#pin-405) | UI tweaks | Improvement | Done | 2026-10-27 |  |
| [PIN-406](#pin-406) | Limit Orders: Filter out Cancelled limit orders from the listing | Improvement | Done | 2026-10-27 |  |
| [PIN-407](#pin-407) | Sidebar: Remove Simulation and Results navigational links | Improvement | Done | 2026-10-28 |  |
| [PIN-408](#pin-408) | Experiment: Improve experiment header | Improvement | Done | 2026-10-28 |  |
| [PIN-409](#pin-409) | Experiment: Market buy and sell | Feature | Done | 2026-10-28 |  |
| [PIN-411](#pin-411) | Application footer | Feature | Done | 2026-10-29 |  |
| [PIN-412](#pin-412) | Research | Epic | Done | 2026-11-01 |  |
| [PIN-413](#pin-413) | Spike: Equibles, SEC EDGAR and Finnhub for Research | — | Done | 2026-10-29 | [PIN-412](#pin-412) |
| [PIN-414](#pin-414) | ADR-0019: Research window | — | Done | 2026-10-29 | [PIN-412](#pin-412) |
| [PIN-415](#pin-415) | Research window shell with a ticker sidebar | — | Done | 2026-10-30 | [PIN-412](#pin-412) |
| [PIN-416](#pin-416) | Research: price history chart | — | Done | 2026-10-30 | [PIN-412](#pin-412) |
| [PIN-417](#pin-417) | Research: company profile and valuation multiples | — | Done | 2026-10-30 | [PIN-412](#pin-412) |
| [PIN-418](#pin-418) | Research: financial statements | — | Done | 2026-10-31 | [PIN-412](#pin-412) |
| [PIN-419](#pin-419) | Research: dividends | — | Done | 2026-10-31 | [PIN-412](#pin-412) |
| [PIN-420](#pin-420) | Research: press releases and SEC filings | — | Done | 2026-10-31 | [PIN-412](#pin-412) |
| [PIN-421](#pin-421) | ADR-0020 + "Buy in experiment…" hand-off from Research | — | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-422](#pin-422) | Research: ticker search by name | — | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-423](#pin-423) | App releases | Feature | Done | 2026-10-29 |  |
| [PIN-424](#pin-424) | App icon | Feature | Done | 2026-10-28 |  |
| [PIN-442](#pin-442) | Restore open Research tickers at launch | — | Done | 2026-11-02 | [PIN-412](#pin-412) |
| [PIN-444](#pin-444) | Research chart dates show a day late east of about UTC+7 | Bug | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-452](#pin-452) | Research: confirm Q4 balance sheets from Equibles aren't missing or wrong | — | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-453](#pin-453) | Research: statements in another currency show an error that Retry can't fix | — | Done | 2026-11-02 | [PIN-412](#pin-412) |
| [PIN-454](#pin-454) | Research: a statement reload started by Refresh can't be cancelled | — | Done | 2026-11-02 | [PIN-412](#pin-412) |
| [PIN-455](#pin-455) | Research: showStatements repeats the section error mapping | — | Done | 2026-11-02 | [PIN-412](#pin-412) |
| [PIN-460](#pin-460) | Research: link filings to sec.gov | — | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-461](#pin-461) | Research chart: cached points go stale when the Mac's time zone changes | Bug | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-462](#pin-462) | ChartPoint traps on a malformed session date | Bug | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-463](#pin-463) | Share session-date parsing between ChartPoint, PriceDateFormatter and Core | — | Done | 2026-11-01 | [PIN-412](#pin-412) |
| [PIN-473](#pin-473) | Persistence: Migrate to SQLite database port | Improvement | Done | 2026-11-03 |  |
| [PIN-474](#pin-474) | ADR: SQLite library supersedes document-based JSON persistence | Improvement | Done | 2026-11-02 | [PIN-473](#pin-473) |
| [PIN-475](#pin-475) | ExperimentRepository port and GRDB adapter | Improvement | Done | 2026-11-02 | [PIN-473](#pin-473) |
| [PIN-476](#pin-476) | Library presentation model and repository-backed experiment models | Improvement | Done | 2026-11-02 | [PIN-473](#pin-473) |
| [PIN-477](#pin-477) | App shell: library window replaces DocumentGroup | Improvement | Done | 2026-11-03 | [PIN-473](#pin-473) |
| [PIN-478](#pin-478) | Research in the sidebar; replace OpenExperiments routing | Improvement | Done | 2026-11-03 | [PIN-473](#pin-473) |
| [PIN-479](#pin-479) | Remove JSON codec and document plumbing; update docs | Improvement | Done | 2026-11-03 | [PIN-473](#pin-473) |
| [PIN-482](#pin-482) | UI cleanup: Ticker/company name search text field change | Improvement | Done | 2026-11-03 |  |
| [PIN-483](#pin-483) | UI change: Action buttons for experiments | Improvement | Done | 2026-11-03 |  |
| [PIN-484](#pin-484) | UI change: Settings issues | Bug | Done | 2026-11-03 |  |
| [PIN-485](#pin-485) | Settings: read the contact email off the main actor | — | Done | 2026-11-03 |  |
| [PIN-489](#pin-489) | Settings: write the contact email off the main actor | — | Done | 2026-11-03 |  |
| [PIN-490](#pin-490) | Fix the NSTableView reentrancy warning at launch | — | Canceled | 2026-11-11 |  |
| [PIN-505](#pin-505) | Research: Migrate to tabbed panes for individual ticker | Improvement | Done | 2026-11-05 |  |
| [PIN-509](#pin-509) | Experiments: Overview cards are different heights | Improvement | Done | 2026-11-06 |  |
| [PIN-510](#pin-510) | Experiments: Stock listings | Feature | Done | 2026-11-06 |  |
| [PIN-511](#pin-511) | Experiments: Live quote on a stock card's Overview | Feature | Done | 2026-11-06 |  |
| [PIN-512](#pin-512) | Experiments: Show and record trade times, to line trades up with market data | Feature | Done | 2026-11-07 |  |
| [PIN-513](#pin-513) | Decimal precision issue | Bug | Done | 2026-11-09 |  |
| [PIN-514](#pin-514) | Experiments: Record a market sale's quote time | Feature | Done | 2026-11-09 |  |
| [PIN-515](#pin-515) | Experiments: Mark trades on market data | Feature | Done | 2026-11-10 |  |
| [PIN-519](#pin-519) | Stock card chart: bars never reload while the app runs | Improvement | Done | 2026-11-11 |  |
| [PIN-520](#pin-520) | Stock card chart: trades are filtered by today's range, not by the bars on screen | Bug | Done | 2026-11-11 |  |
| [PIN-521](#pin-521) | Stock card chart: the legend lists Buy and Sell even when only one is on the chart | Improvement | Canceled | 2026-11-10 |  |
| [PIN-522](#pin-522) | Stock card chart: priceChart(of:) changes observed state while a view draws | Improvement | Done | 2026-11-12 |  |
| [PIN-523](#pin-523) | Charts: both window models track a chart's loading task; PriceChartModel could own it | Improvement | Done | 2026-11-12 |  |
| [PIN-524](#pin-524) | Stock cards: the Chart's 1M range asks again for bars the Overview loaded | Improvement | Done | 2026-11-13 |  |
| [PIN-528](#pin-528) | AppKit logs "Invalid view geometry: width is negative" while switching experiments | Bug | Canceled | 2026-11-12 |  |
| [PIN-529](#pin-529) | Research: follow-ups to section error handling (PIN-455 review) | Improvement | Done | 2026-11-15 |  |
| [PIN-530](#pin-530) | Lint: fail when Core or Presentation imports a framework outside its allow-list | Improvement | Done | 2026-11-14 |  |
| [PIN-531](#pin-531) | ADR-0009: record that CI pins its lint tools and downloads them through the GitHub API | Improvement | Done | 2026-11-14 |  |

## Moved to GitHub

Stories still open in Linear on 2026-12-14 became these issues and specs. PIN-529 is also listed above, since Linear had marked it Done. Pull request [#75](https://github.com/cebartling/investment-simulator-2026/pull/75) had already done its stories, PIN-465 to PIN-472.

| Linear | Issue | Spec |
| --- | --- | --- |
| PIN-465 | [#77](https://github.com/cebartling/investment-simulator-2026/issues/77) | [Research: StatementTableLoader.answer duplicates the "retry can't help" error set](../0077-statement-loader-duplicates-retry-cant-help-set.md) |
| PIN-466 | [#78](https://github.com/cebartling/investment-simulator-2026/issues/78) | [Research: MarketDataError.emptyReason's default lets a new case skip classification](../0078-empty-reason-default-skips-classification.md) |
| PIN-467 | [#80](https://github.com/cebartling/investment-simulator-2026/issues/80) | [Research: unsupportedCurrency empty state reads wrong in non-statement sections](../0080-unsupported-currency-empty-state-outside-statements.md) |
| PIN-468 | [#82](https://github.com/cebartling/investment-simulator-2026/issues/82) | [Research: statements show "No financial statements" when only older periods are in another currency](../0082-statements-no-data-when-older-periods-other-currency.md) |
| PIN-469 | [#81](https://github.com/cebartling/investment-simulator-2026/issues/81) | [Research: pin the unsupportedCurrency empty state for every section, not just dividends](../0081-pin-unsupported-currency-for-every-section.md) |
| PIN-470 | [#83](https://github.com/cebartling/investment-simulator-2026/issues/83) | [Research: remember empty statement selections so re-showing them doesn't re-request](../0083-remember-empty-statement-selections.md) |
| PIN-471 | [#84](https://github.com/cebartling/investment-simulator-2026/issues/84) | [Research: showStatements still hand-rolls the skeleton of load(_:from:)](../0084-show-statements-hand-rolls-load-skeleton.md) |
| PIN-472 | [#79](https://github.com/cebartling/investment-simulator-2026/issues/79) | [Research: fold emptyReason into sectionState() and fix its doc comment](../0079-fold-empty-reason-into-section-state.md) |
| PIN-481 | [#85](https://github.com/cebartling/investment-simulator-2026/issues/85) | [Persistence: corrupt-row details show a raw enum dump instead of a description](../0085-corrupt-row-details-show-enum-dump.md) |
| PIN-486 | [#86](https://github.com/cebartling/investment-simulator-2026/issues/86) | [Record in an ADR that Settings shows the stored contact email](../0086-adr-settings-shows-stored-contact-email.md) |
| PIN-487 | [#87](https://github.com/cebartling/investment-simulator-2026/issues/87) | [Settings: rethink the bullet placeholder in the API key field](../0087-settings-api-key-bullet-placeholder.md) |
| PIN-488 | [#88](https://github.com/cebartling/investment-simulator-2026/issues/88) | [SettingsModel tests: cover the remaining email-loading paths](../0088-settings-model-email-loading-tests.md) |
| PIN-525 | [#89](https://github.com/cebartling/investment-simulator-2026/issues/89) | [Core: Purchase.sessionDate repeats Quote.sessionDate's switch](../0089-purchase-session-date-repeats-quote-switch.md) |
| PIN-526 | [#90](https://github.com/cebartling/investment-simulator-2026/issues/90) | [Tests: ids come from UUID(), against the no-system-randomness rule](../0090-tests-ids-from-uuid.md) |
| PIN-529 | [#76](https://github.com/cebartling/investment-simulator-2026/issues/76) | [Research: follow-ups to section error handling](../0076-research-section-error-handling-follow-ups.md) |

## Entries

<a id="pin-396"></a>
### PIN-396: Main window layout

Done 2026-10-24 · labels: Feature

> PIN-396 ("Main window layout", Todo, Feature) asks for a main window with navigation on the left and the current view on the right. Right now the window shows only a centered `Text(AppMetadata.displayName)` (`Sources/InvestmentSimulator/ContentView.swift`). This issue builds the two-column shell that later screens will plug into. …

<a id="pin-397"></a>
### PIN-397: Window management: Remember size and location

Done 2026-10-24 · labels: Improvement

> The goal: the main window should remember its size and location across launches. When I groomed this ticket (2026-10-24), I assumed SwiftUI's `WindowGroup` restores the window frame only through state restoration. If so, macOS's "Close windows when quitting an app" setting (on by default) would turn restoration off. The plan was to add AppKit frame autosave (`NSWindow.setFrameAutosaveName`) through an `NSViewRepresentable`. …

<a id="pin-398"></a>
### PIN-398: Experiment: Create an experiment

Done 2026-10-25 · labels: Feature

> The original request: An experiment starts with a cash balance. We need a form to set the cash balance. The detail view should show this cash balance prominently. Decisions made while grooming (2026-10-24): **"Experiment" replaces "scenario"** in code and UI. ADR-0005's `Scenario` and `ScenarioCoding` become `Experiment` and `ExperimentCoding`. Accepted ADRs aren't edited, so CLAUDE.md records the rename. …

<a id="pin-399"></a>
### PIN-399: Window management: remember document window size and location

Done 2026-10-25 · labels: —

> PIN-398 switched the app from `WindowGroup` to `DocumentGroup`, which undid PIN-397: window size and position are no longer remembered. Observed in the bundled app on 2026-10-24: A document window resized to 1100×700 at (200, 150), closed and reopened, came back at the default 900×452, cascaded. New documents always open at the default size. …

<a id="pin-400"></a>
### PIN-400: Experiment: Purchase an investment

Done 2026-10-25 · labels: Feature

> PIN-400 asks for two things: buy an investment and link it to the experiment, and deduct the purchase from the experiment's cash balance. Today an experiment holds only a cash balance (PIN-398). …

<a id="pin-401"></a>
### PIN-401: Experiment: Create limit order

Done 2026-10-26 · labels: Feature

> Original request. Specify a price or percent profit. Calculate price from percent profit. All limit orders expire after 90 days. PIN-401 has two bullets: specify a price or a percent profit (and calculate the price from the percent), and all limit orders expire after 90 days. …

<a id="pin-402"></a>
### PIN-402: Experiment: Get price updates via API

Done 2026-10-26 · labels: Feature

> Pull price updates for the day for a ticker symbol. Would like to see fairly granular updates throughout the day. Replay the day's price updates and trigger any limit orders. This probably requires a paid account with Equibles.com. Test API key capabilities to see if support is there.

<a id="pin-403"></a>
### PIN-403: Celebration confetti when a buy or sell event occurs

Done 2026-10-26 · labels: Improvement

> Original request (title only): *Celebration confetti when a buy or sell event occurs.*. Give the user a short burst of confetti over the experiment window when they buy shares or when a sell limit order fills. It's a small piece of delight that marks the two moments money changes hands in an experiment. Definitions. …

<a id="pin-404"></a>
### PIN-404: Experiment: Create limit buy order

Done 2026-10-27 · labels: Feature

> PIN-401 added sell limit orders on purchases, and PIN-402 fills them from Equibles daily bars (ADR-0013). This issue adds the other side: a **buy limit order** on a ticker. The order buys shares once the price drops to its limit, and the fill becomes a new purchase. Decisions made while grooming (2026-10-26): **Open buy orders reserve cash.** Limit × shares can't be spent on other buys while the order is open. …

<a id="pin-405"></a>
### PIN-405: UI tweaks

Done 2026-10-27 · labels: Improvement

> The Buy Investment, Buy Limit and Sell Limit sheets pack their rows tightly because they use the default macOS `.columns` form style. Switch them, plus New Experiment so every sheet matches, to the grouped form style (the System Settings look), which gives each row more vertical padding. …

<a id="pin-406"></a>
### PIN-406: Limit Orders: Filter out Cancelled limit orders from the listing

Done 2026-10-27 · labels: Improvement

<a id="pin-407"></a>
### PIN-407: Sidebar: Remove Simulation and Results navigational links

Done 2026-10-28 · labels: Improvement

> The sidebar lists three sections, Experiment, Simulation and Results. Simulation and Results are placeholders: selecting either shows only a `ContentUnavailableView` with the section's title. Remove those two, and keep the sidebar as a one-item list showing Experiment, so the shell is there when real sections arrive. Decisions. **Keep a one-item sidebar** (chosen over removing `NavigationSplitView` or hiding the cases). …

<a id="pin-408"></a>
### PIN-408: Experiment: Improve experiment header

Done 2026-10-28 · labels: Improvement

> Groomed plan (from an interview, 2026-10-27) Today the Experiment header shows only a "Cash Balance" caption, the cash in 56pt, and a "reserved for buy orders" line when buy orders hold cash (`ExperimentDetailView.cashHeader`). Replace it with a header that names the experiment and shows a row of stat tiles covering both cash and performance. Everything ships as **one issue / one branch / one PR**. Target layout. …

<a id="pin-409"></a>
### PIN-409: Experiment: Market buy and sell

Done 2026-10-28 · labels: Feature

> Sell shares of a purchase right away at the market price, as the counterpart to today's market buy. List every sale, market or limit fill, with its realized gain. Rename the buy side so the four order kinds read consistently. Decisions (groomed 2026-10-27) **Buy side:** behavior unchanged. Rename only: toolbar **Buy…** → **Market Buy…**, sheet title "Buy Investment" → "Market Buy". Keep **Buy Limit…** beside it. …

<a id="pin-411"></a>
### PIN-411: Application footer

Done 2026-10-29 · labels: Feature

> Polish: give each experiment window a Mac-style status bar (footer) across the full window width, under both the sidebar and the detail pane. It shows the document's file and the state of the price feed, and holds the Refresh Prices control. This also declutters the Experiment header: the price status moves out of it rather than being duplicated. Groomed 2026-10-28 by interviewing the issue author. …

<a id="pin-412"></a>
### PIN-412: Research

Done 2026-11-01 · labels: Epic

> Add a **Research** window where the user can look up a stock before trading it in an experiment: quote and price history, company fundamentals, and the company's own press releases and SEC filings. A "Buy in experiment…" action hands the ticker to an open experiment's Market Buy / Buy Limit sheet. …

<a id="pin-413"></a>
### PIN-413: Spike: Equibles, SEC EDGAR and Finnhub for Research

Done 2026-10-29 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Find out exactly what Equibles offers for each Research section, and compare it with two free sources, **SEC EDGAR** and **Finnhub**, before the ADR and the adapter work start. …

<a id="pin-414"></a>
### PIN-414: ADR-0019: Research window

Done 2026-10-29 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on the PIN-413 spike's findings. …

<a id="pin-415"></a>
### PIN-415: Research window shell with a ticker sidebar

Done 2026-10-30 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Follows [ADR-0019](https://github.com/cebartling/investment-simulator-2026/blob/main/docs/adr/0019-research-window.md) (PIN-414). **The scene:** an app-wide `Window("Research", id: "research")` with `.keyboardShortcut("r", modifiers: [.command, .shift])`. …

<a id="pin-416"></a>
### PIN-416: Research: price history chart

Done 2026-10-30 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on PIN-415. A Swift Charts line of daily closes in each ticker tab, using the existing `DailyPriceProviding` port (`dailyBars. …

<a id="pin-417"></a>
### PIN-417: Research: company profile and valuation multiples

Done 2026-10-30 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on PIN-415. **Profile:** `companyName`, `industry` and `marketCap` come from the `valuation-multiples` response, because Equi. …

<a id="pin-418"></a>
### PIN-418: Research: financial statements

Done 2026-10-31 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on PIN-415. Income statement, balance sheet and cash flow from `GET /v1/stocks/{ticker}/financial-statements/{income|balance|. …

<a id="pin-419"></a>
### PIN-419: Research: dividends

Done 2026-10-31 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on PIN-415. Dividend history (ex-date and amount per share) from `GET /v1/stocks/{ticker}/dividends`. …

<a id="pin-420"></a>
### PIN-420: Research: press releases and SEC filings

Done 2026-10-31 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on PIN-415. **Press releases:** `GET /v1/stocks/{ticker}/ir-news`, newest first: date, headline, summary when there is one, a. …

<a id="pin-421"></a>
### PIN-421: ADR-0020 + "Buy in experiment…" hand-off from Research

Done 2026-11-01 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on PIN-415. A "Buy in experiment…" action on a Research tab opens Market Buy or Buy Limit in an experiment window, with the tic. …

<a id="pin-422"></a>
### PIN-422: Research: ticker search by name

Done 2026-11-01 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Builds on the spike (PIN-413) and the window shell (<issue id="2733235b-d68c-4e5d-ae00-1d432af36218" label="PIN-415" href="https://linea. …

<a id="pin-423"></a>
### PIN-423: App releases

Done 2026-10-29 · labels: Feature

> The app can only be built on this Mac: `just bundle` makes an ad-hoc signed `build/Investment Simulator.app` that Gatekeeper rejects on any other machine. There are no git tags and no GitHub Releases. `Resources/Info.plist` is fixed at `0.1.0` (build `1`). ADR-0006 says Developer ID signing, hardened runtime and notarization must be added "before any distribution outside this machine". …

<a id="pin-424"></a>
### PIN-424: App icon

Done 2026-10-28 · labels: Feature

> Split out of PIN-423 (App releases) during grooming on 2026-10-28. The app has no icon. `Resources/Info.plist` has no `CFBundleIconFile`/`CFBundleIconName`, and `just bundle` copies nothing into `Contents/Resources`, so the Dock, Finder and the released download all show the generic app icon. …

<a id="pin-442"></a>
### PIN-442: Restore open Research tickers at launch

Done 2026-11-02 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412 (Research). Follows PIN-415. Open Research tickers survive closing and reopening the window, but not quitting the app. …

<a id="pin-444"></a>
### PIN-444: Research chart dates show a day late east of about UTC+7

Done 2026-11-01 · labels: Bug · parent: [PIN-412](#pin-412)

> Part of PIN-412. Found in review of PIN-416 (PR #34). `ChartPoint` (`Sources/InvestmentSimulatorPresentation/ResearchTabModel.swift`) places each session's close at **noon in New York**. Swift Charts lays out and labels its date axis in the **user's** time zone. …

<a id="pin-452"></a>
### PIN-452: Research: confirm Q4 balance sheets from Equibles aren't missing or wrong

Done 2026-11-01 · labels: — · parent: [PIN-412](#pin-412)

> From the code review of PIN-418 ([#38](https://github.com/cebartling/investment-simulator-2026/pull/38)). …

<a id="pin-453"></a>
### PIN-453: Research: statements in another currency show an error that Retry can't fix

Done 2026-11-02 · labels: — · parent: [PIN-412](#pin-412)

> From the code review of PIN-418 ([#38](https://github.com/cebartling/investment-simulator-2026/pull/38)). …

<a id="pin-454"></a>
### PIN-454: Research: a statement reload started by Refresh can't be cancelled

Done 2026-11-02 · labels: — · parent: [PIN-412](#pin-412)

> From the code review of PIN-418 ([#38](https://github.com/cebartling/investment-simulator-2026/pull/38)). …

<a id="pin-455"></a>
### PIN-455: Research: showStatements repeats the section error mapping

Done 2026-11-02 · labels: — · parent: [PIN-412](#pin-412)

> From the code review of PIN-418 ([#38](https://github.com/cebartling/investment-simulator-2026/pull/38)). …

<a id="pin-460"></a>
### PIN-460: Research: link filings to sec.gov

Done 2026-11-01 · labels: — · parent: [PIN-412](#pin-412)

> ADR-0019 says filing rows link to [sec.gov](http://sec.gov) once the SEC contact email is saved, and to the Equibles page without it. …

<a id="pin-461"></a>
### PIN-461: Research chart: cached points go stale when the Mac's time zone changes

Done 2026-11-01 · labels: Bug · parent: [PIN-412](#pin-412)

> Part of PIN-412. Found in the review of PR [#43](https://github.com/cebartling/investment-simulator-2026/pull/43) (<issue id="57a7c276-233a-4617-a522-453c401a9e12" label="PIN-444" href="https://linear.app/pintail-consulting/is. …

<a id="pin-462"></a>
### PIN-462: ChartPoint traps on a malformed session date

Done 2026-11-01 · labels: Bug · parent: [PIN-412](#pin-412)

> Part of PIN-412. Found in the review of PR [#43](https://github.com/cebartling/investment-simulator-2026/pull/43) (<issue id="57a7c276-233a-4617-a522-453c401a9e12" label="PIN-444" href="https://linear.app/pintail-consulting/is. …

<a id="pin-463"></a>
### PIN-463: Share session-date parsing between ChartPoint, PriceDateFormatter and Core

Done 2026-11-01 · labels: — · parent: [PIN-412](#pin-412)

> Part of PIN-412. Found in the review of PR [#43](https://github.com/cebartling/investment-simulator-2026/pull/43) (<issue id="57a7c276-233a-4617-a522-453c401a9e12" label="PIN-444" href="https://linear.app/pintail-consulting/is. …

<a id="pin-473"></a>
### PIN-473: Persistence: Migrate to SQLite database port

Done 2026-11-03 · labels: Improvement

> Replace the document-based `.invsim` JSON model with one app-wide SQLite database (GRDB) in `~/Library/Application Support/Investment Simulator/`. The app becomes a library: a `NavigationSplitView` whose sidebar holds a **Research** entry and all experiments, with the selected item's detail in the same window. No import of old `.invsim` files, and no JSON export. …

<a id="pin-474"></a>
### PIN-474: ADR: SQLite library supersedes document-based JSON persistence

Done 2026-11-02 · labels: Improvement · parent: [PIN-473](#pin-473)

> Part of PIN-473. Record the decision to replace `.invsim` JSON documents with an app-wide SQLite database (GRDB) and a library-style single window. New ADR in `docs/adr/` (use `template.md`), added to `docs/adr/README.md`. Supersedes ADR-0005. …

<a id="pin-475"></a>
### PIN-475: ExperimentRepository port and GRDB adapter

Done 2026-11-02 · labels: Improvement · parent: [PIN-473](#pin-473)

> Part of PIN-473. Depends on the ADR sub-issue. Core owns an async `ExperimentRepository` port; the Persistence target implements it over GRDB. Core: `ExperimentRepository` protocol (list, load, save, rename, duplicate, delete) and any list-summary value type. …

<a id="pin-476"></a>
### PIN-476: Library presentation model and repository-backed experiment models

Done 2026-11-02 · labels: Improvement · parent: [PIN-473](#pin-473)

> Part of PIN-473. Depends on the repository sub-issue. Presentation models for the library, and experiment models that load and save through `ExperimentRepository` instead of a document binding. …

<a id="pin-477"></a>
### PIN-477: App shell: library window replaces DocumentGroup

Done 2026-11-03 · labels: Improvement · parent: [PIN-473](#pin-473)

> Part of PIN-473. Depends on the library presentation model sub-issue. Replace `DocumentGroup` with a single window: `NavigationSplitView` with an experiment sidebar and the selected experiment's detail. …

<a id="pin-478"></a>
### PIN-478: Research in the sidebar; replace OpenExperiments routing

Done 2026-11-03 · labels: Improvement · parent: [PIN-473](#pin-473)

> Part of PIN-473. Depends on the app shell sub-issue. Research becomes a sidebar entry alongside the experiments, in the same window, and "Buy in Experiment" no longer needs cross-window routing. …

<a id="pin-479"></a>
### PIN-479: Remove JSON codec and document plumbing; update docs

Done 2026-11-03 · labels: Improvement · parent: [PIN-473](#pin-473)

> Part of PIN-473. Depends on the app shell and Research sub-issues. Delete everything left over from the `.invsim` document model and bring the docs in line. …

<a id="pin-482"></a>
### PIN-482: UI cleanup: Ticker/company name search text field change

Done 2026-11-03 · labels: Improvement

> The ticker/company name search text field just hangs out in the middle of the view. I'd like a persistent header at the top of this view that houses this search. …

<a id="pin-483"></a>
### PIN-483: UI change: Action buttons for experiments

Done 2026-11-03 · labels: Improvement

> The action buttons for making market and limit purchases reside in the top right hand corner. I'd really like that in that next line with the experiment header. Use text instead of icons. I don't know what those icons really mean. …

<a id="pin-484"></a>
### PIN-484: UI change: Settings issues

Done 2026-11-03 · labels: Bug

> The email reverts back to the placeholder text (`you@example.com`) after I enter it and save the email address into the Keychain. The API key also does not look like it has been populated. Mask the API key. …

<a id="pin-485"></a>
### PIN-485: Settings: read the contact email off the main actor

Done 2026-11-03 · labels: —

> From the code review of PIN-484 (PR [#54](https://github.com/cebartling/investment-simulator-2026/pull/54)). …

<a id="pin-489"></a>
### PIN-489: Settings: write the contact email off the main actor

Done 2026-11-03 · labels: —

> Follow-up from the code review of PR [cebartling/investment-simulator-2026#57](https://github.com/cebartling/investment-simulator-2026/pull/57) (PIN-485). PIN-485 moved the contact email *read* off the main actor, but `SettingsModel.saveEmail()` and `removeEmail()` still call `ContactEmailStoring.setContactEmail` synchronously on the main actor. …

<a id="pin-490"></a>
### PIN-490: Fix the NSTableView reentrancy warning at launch

Canceled 2026-11-11 · labels: —

> Running `just run` on `main` (after PIN-489, `9e03111`) logs this twice at launch, about a quarter of a second apart: ``` WARNING: Application performed a reentrant operation in its NSTableView delegate. This warning will become an assert in the future. ``` Why it matters. AppKit says the warning will become an assert, so a future macOS could crash the app at launch. What is known. …

<a id="pin-505"></a>
### PIN-505: Research: Migrate to tabbed panes for individual ticker

Done 2026-11-05 · labels: Improvement

> A research view for a ticker dumps all the information onto one single view and you have to use a scroll bar to see it. I'd really like to see this cleaned up and using tabs to get at the various pieces of information. We'll also be doing some advanced analyses and those should be represented in tabs also. …

<a id="pin-509"></a>
### PIN-509: Experiments: Overview cards are different heights

Done 2026-11-06 · labels: Improvement

> Expand the height of all cards to match the tallest. {"type":"image","attrs":{"src":"https://uploads.linear.app/75b987be-865f-4ce9-b09a-3eab610d0038/73b6eee6-4746-4e7f-8997-119557923971/56016afc-d926-49d5-b15a-6a0f6d1a0e90?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzc1Yjk4N2JlLTg2NWYtNGNlOS1iMDlhLTNlYWI2MTBkMDAzOC83M2I2ZWVlNi00NzQ2LTRlN2YtODk5Ny0xMTk1NTc5MjM5NzEvNTYwMTZhZmMtZDkyNi00OWQ1LWIxNWEtNmEwZjZkMWEwZTkwIiwi. …

<a id="pin-510"></a>
### PIN-510: Experiments: Stock listings

Done 2026-11-06 · labels: Feature

> Currently we list purchases in one list and sales in a second list: {"type":"image","attrs":{"src":"https://uploads.linear.app/75b987be-865f-4ce9-b09a-3eab610d0038/82af1166-27e1-4665-9684-f60c1ff86451/109f5f44-ec1c-4c65-a409-d83ea0364087?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzc1Yjk4N2JlLTg2NWYtNGNlOS1iMDlhLTNlYWI2MTBkMDAzOC84MmFmMTE2Ni0yN2UxLTQ2NjUtOTY4NC1mNjBjMWZmODY0NTEvMTA5ZjVmNDQtZWMxYy00YzY1LWE0MDktZDgzZ. …

<a id="pin-511"></a>
### PIN-511: Experiments: Live quote on a stock card's Overview

Done 2026-11-06 · labels: Feature

> Follow-up to PIN-510 (stock cards). PIN-510 adds an Overview pane to each stock card. …

<a id="pin-512"></a>
### PIN-512: Experiments: Show and record trade times, to line trades up with market data

Done 2026-11-07 · labels: Feature

> Follow-up to PIN-510 (stock cards). The Purchases and Sales tables on a stock card show only the day of each trade, such as "Nov 2, 2026". Two buys or sales on one day can't be told apart, and a trade can't be lined up with the price it was made at, the daily bars or a quote. Why. …

<a id="pin-513"></a>
### PIN-513: Decimal precision issue

Done 2026-11-09 · labels: Bug

> We should only be displaying two significant digits for money decimal values. …

<a id="pin-514"></a>
### PIN-514: Experiments: Record a market sale's quote time

Done 2026-11-09 · labels: Feature

> Follow-up to PIN-512 (item 2). PIN-512 shipped item 1: stock cards now. …

<a id="pin-515"></a>
### PIN-515: Experiments: Mark trades on market data

Done 2026-11-10 · labels: Feature

> Follow-up to PIN-512 (item 3). PIN-512 shipped item 1: stock cards now. …

<a id="pin-519"></a>
### PIN-519: Stock card chart: bars never reload while the app runs

Done 2026-11-11 · labels: Improvement

> From the `/code-review xhigh` pass on PIN-515 (branch `pin-515-trades-on-card-chart`). Introduced there; ADR-0027 accepts it under Consequences, and this issue is to revisit it. A card's chart loads each range once and keeps it until the app quits. …

<a id="pin-520"></a>
### PIN-520: Stock card chart: trades are filtered by today's range, not by the bars on screen

Done 2026-11-11 · labels: Bug

> From the `/code-review xhigh` pass on PIN-515 (branch `pin-515-trades-on-card-chart`). Introduced there. A card's chart keeps each range's bars for the app's run (ADR-0027). But each time the chart draws, its trades are filtered by the range as it stands now. …

<a id="pin-521"></a>
### PIN-521: Stock card chart: the legend lists Buy and Sell even when only one is on the chart

Canceled 2026-11-10 · labels: Improvement

> From the `/code-review xhigh` pass on PIN-515 (branch `pin-515-trades-on-card-chart`). Introduced there. The chart's color and symbol scales always name both Buy and Sell, so the legend lists both whenever any trade is marked. …

<a id="pin-522"></a>
### PIN-522: Stock card chart: priceChart(of:) changes observed state while a view draws

Done 2026-11-12 · labels: Improvement

> From the `/code-review xhigh` pass on PIN-515 (branch `pin-515-trades-on-card-chart`). Introduced there. `MainWindowModel.priceChart(of:)` creates a card's chart the first time it's asked for and stores it in `priceCharts`, which is observed. …

<a id="pin-523"></a>
### PIN-523: Charts: both window models track a chart's loading task; PriceChartModel could own it

Done 2026-11-12 · labels: Improvement

> From the `/code-review xhigh` pass on PIN-515 (branch `pin-515-trades-on-card-chart`). The copy was introduced there, when the stock card got Research's chart. `MainWindowModel.showRange(_:of:)` and `ResearchWindowModel.showRange(_:for:)` each keep a task per ticker. …

<a id="pin-524"></a>
### PIN-524: Stock cards: the Chart's 1M range asks again for bars the Overview loaded

Done 2026-11-13 · labels: Improvement

> From the `/code-review xhigh` pass on PIN-515 (branch `pin-515-trades-on-card-chart`). Introduced there. …

<a id="pin-528"></a>
### PIN-528: AppKit logs "Invalid view geometry: width is negative" while switching experiments

Canceled 2026-11-12 · labels: Bug

> While checking PIN-490 on `main` (`68b3c04`), the debug build logged this AppKit runtime issue 18 times in about 26 seconds: ``` Invalid view geometry: width is negative. …

<a id="pin-529"></a>
### PIN-529: Research: follow-ups to section error handling (PIN-455 review)

Done 2026-11-15 · labels: Improvement · continued in [#76](../0076-research-section-error-handling-follow-ups.md)

> Eight follow-ups from the code review of PIN-455 (PR <pull-request id="21178376-7080-415f-9147-e02141e3794e" label="cebartling/investment-simulator-2026#48" href="https://linear.app/pintail-consulting/review/share-section-error-mapping-between-load-and-showst. …

<a id="pin-530"></a>
### PIN-530: Lint: fail when Core or Presentation imports a framework outside its allow-list

Done 2026-11-14 · labels: Improvement

> ADR-0001 and ADR-0008 both list this under "Revisit". Core may import only Foundation. Presentation may import only Foundation, Observation and Core (ADR-0001, ADR-0004, CLAUDE.md). SwiftPM enforces only part of that rule. It stops a target importing a package target it doesn't depend on, such as GRDB or an adapter. It doesn't stop system frameworks. …

<a id="pin-531"></a>
### PIN-531: ADR-0009: record that CI pins its lint tools and downloads them through the GitHub API

Done 2026-11-14 · labels: Improvement

> ADR-0009 still describes how CI installed its tools when the ADR was accepted. The workflow has changed twice since then: **Its Decision** says "Tools are installed with Homebrew (`just`, `swiftformat`, `swiftlint`)". Since PR #14 (2026-10-25), `ci.yml` pins SwiftFormat and SwiftLint by version and SHA-256. …
