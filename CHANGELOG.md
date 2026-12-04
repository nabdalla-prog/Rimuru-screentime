# Changelog

All notable changes to this plugin. Versions follow `manifest.json`; each is a tagged release on GitHub.

## [0.8.3] - 2026-12-03

### Security
- The Settings text fields no longer paste. Pasting made Qt read the whole clipboard before cutting it to the field's 60 characters, and on Wayland that read comes from the program that owns the clipboard, so a malicious one could stream without end and stall or exhaust the shell once you pressed paste. Qt offers no bounded read, so the plugin now never reads the clipboard at all. Found in the marketplace review of 0.8.2.

### Changed
- Paste (Ctrl+V, Shift+Insert) does nothing in the Settings text fields; type the name or limit instead. Copy and cut still work.

## [0.8.2] - 2026-11-16

### Fixed
- The Settings text fields show a text cursor again. 0.8.1 made them read-only to Qt, and Qt draws no cursor in a read-only field, so the fields now draw their own.
- Enter in the first box of Custom names or Daily limits moves to the second box. Before, focus fell back to the popup and the next keys you typed were taken as its shortcuts.

## [0.8.1] - 2026-11-16

### Security
- The text fields in Settings no longer read the clipboard on their own. An editable Qt text field reads the whole clipboard whenever it changes, even while Settings is closed, so a program that owns the clipboard could stall or exhaust the shell by streaming endless text. The fields are now read-only to Qt and handle typing themselves; the clipboard is read only when you press the paste shortcut. Found in the marketplace review of 0.8.0.

### Changed
- Because of the above, the Settings text fields have no undo and no input-method composition, and middle-click paste is off. Typing, selection, copy, cut and paste work as before.

## [0.8.0] - 2026-11-05

### Added
- Focused Chromium site time under each browser's app total. Hover a browser in the popup to see domains such as `youtube.com`. The optional Chromium companion extension supplies the hostname; page titles are not stored. (#1, thanks Abdy)
- Daily site limits through the existing limit setting (`tab:youtube.com`). They use the existing one-per-day notification and urgent bar colour.
- The first-run hint and install instructions explain optional browser extension tracking.

### Changed
- Hovering a Chromium browser in the donut or app list now splits its slice into site domains. Hovering a site row highlights the corresponding ring segment and shows its time in the center; leaving the chart returns to the app view.
- Recent history stores site detail alongside apps and projects; browser time without a known domain appears as unclassified when site detail is available.
- The browser host refreshes unchanged site state every 20 seconds, reducing disk writes while the plugin accepts state up to 30 seconds old.

### Security
- Screen-time history is now private to your user: its folder is `0700` and `history.json` `0600`, including folders and files left readable by everyone by older releases (fixed on the next start). The history lists the apps and, with the extension, the sites you use, so other accounts on the same machine should not be able to read it.

### Fixed
- The bar widget and popup show your data under replacement bars whose shell doesn't hand widgets the tracking service directly; before, they stayed empty while tracking kept running (#2, thanks Nitai).
- The app legend rows no longer overlap when the stable hover target is active.
- Hovering a browser splits only its app slice into tab slices; the other apps retain their positions and proportions.
- Legend selection stays stable while the history refreshes under a stationary cursor.

## [0.7.0] - 2026-10-04

### Added
- Idle detection: after a few minutes without keyboard or mouse input (5 by default; 2, 10, 15 or off in Settings > Tracking, or `omarchy-shell rimuru.screentime idle N`) counting pauses, and the minutes spent waiting for it are taken back. Apps that keep the screen awake, such as a playing video, still count. The bar tooltip says when tracking is paused, and `status` shows `idle=`.
- Daily app limits: give an app a time budget (Settings > Tracking > Daily limits, or `omarchy-shell rimuru.screentime limit <app> 1h`). Reaching it sends one desktop notification that day, turns the bar icon the theme's urgent colour, and the popup shows every limit with the time left. `omarchy-shell rimuru.screentime limits` lists them.
- Break reminder (off by default): a gentle notification after 30, 45, 60 or 90 minutes of screen time without a break, set in Settings > Breaks or with `omarchy-shell rimuru.screentime breaks 60`. Two minutes away counts as a break.
- Projects in the terminal: terminal time is also filed under the project folder it happens in (the nearest folder with `.git`, `package.json`, `pyproject.toml` and similar), and the popup lists the day's top projects when there are any. Only folder names are stored. Can be turned off in Settings > Tracking; `omarchy-shell rimuru.screentime projects` lists today's.
- A tip in the popup that offers a one-tap daily limit for today's most used app, so the feature can be found without opening the settings. It disappears once a limit exists, or for good with its ×.

## [0.6.2] - 2026-09-20

### Fixed
- The documented and CI test command `node --test tests/` fails on Node 22 to 24, where a directory is treated as a module. It is now `node --test tests/*.test.js`.

## [0.6.1] - 2026-09-20

### Added
- The plugin now notices when a newer version has been installed while the old one is still running (Omarchy keeps a plugin loaded until the shell restarts) and shows a notice in the bar tooltip and at the top of the popup asking for `omarchy restart shell`.
- Screenshots, a Requirements section with tested versions, update and remove instructions, a Troubleshooting table and a Known limitations section in the README.
- `tools/preview.sh`, which renders the popup on its own with made-up data.
- Community files (`CONTRIBUTING`, `SECURITY`, `CODE_OF_CONDUCT`, issue and pull request templates) and a GitHub Actions workflow that runs the tests.

### Changed
- Every read of the tracking service falls back to a default and calls to newer service functions are guarded, so the popup and bar can't be broken by an older service running beside newer files. The widget and service also agree on a contract level (`apiLevel`) and the popup says so when they don't.
- The README no longer claims plugin code hot-reloads: it doesn't, a restart is needed.

## [0.6.0] - 2026-09-20

### Added
- An optional faint background picture behind the popup: off, a built-in original slime drawing (the default, at the faintest strength), or a picture you choose by path. Strength (three levels, always a watermark), fill or fit, and a status message if a file can't be loaded.
- A Background card in the settings, and `omarchy-shell rimuru.screentime background off|slime|/path`.

### Fixed
- A path starting with `~/` was read as `/…` when the home folder was unknown.

## [0.5.0] - 2026-09-20

### Added
- A settings menu (gear, the `c` key, or `omarchy-shell rimuru.screentime settings`): icon-only mode, insights and yearly-overview toggles, playful extras, weekly graph reach (12, 24, 36 or 52 weeks), storage readout, daily goal, ignored apps with tap-to-ignore suggestions, custom app names, and *Reset today* / *Wipe all history* behind repeated confirmation.
- Key hints (`f`), day keys `1`–`7`, a ★ on the busiest week, a *recharge month* card in the yearly view, a first-run hint, and an hourglass that turns over on the hour.

## [0.4.0] - 2026-09-20

### Added
- A yearly overview: a bar per month and highlights (days tracked, average day, longest streak and break, peak day, busiest week, top months, weekday rhythm), with paging through every recorded year. Open it with *Year ›*, the hourglass, `y`, or `omarchy-shell rimuru.screentime year`.
- A permanent per-day archive: days older than 365 are no longer dropped, their totals are kept forever. `history.json` is now version 2; older files load unchanged.

## [0.3.0] - 2026-09-20

### Added
- A donut chart of the day's apps with a legend that highlights in step with it, a *Show more* list, a week-by-week trend that pages back through up to 52 weeks with day inspection, and insights (top app, comparison with the day before, busiest day).
- Keyboard control of the popup.

## [0.2.0] - 2026-09-20

### Added
- Terminals are filed under the command running in them, Steam games show their title, browsers and Chromium web apps are folded to one name, ignored apps and custom names, and a daily goal with a ✓ in the bar.
- Time that crosses midnight is split between the two days; the screensaver and desktop portals are never counted.

## [0.1.0] - 2026-09-20

### Added
- First release: today's total per app in the bar, with a popup breakdown and a 7-day strip. Local-only history, paused while locked. Plugin id `rimuru.screentime`.
