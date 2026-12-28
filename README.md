# Live Ticker

A small, always-on-top score crawl that sits in a corner of your screen (upper right by default), in the spirit of the old My Yahoo! desktop ticker. Plain white text on black; the only motion is the scroll.

- **Only games in progress.** No finals, no upcoming games, no news.
- **Grouped by sport, then by time remaining.** College and pro count as separate sports, as do men's and women's college games. The group name (e.g. COLLEGE FOOTBALL) appears once at the start of its group. Within a group, the game closest to ending comes first. Order: FBS football, FCS football, Division II football, Division III football, men's and women's college basketball, college baseball, college softball, men's and women's college lacrosse, men's college hockey, then pro football (NFL/CFL/UFL), pro basketball (NBA/WNBA), MLB, NHL, soccer, pro lacrosse.
- **National Weather Service warnings** start the ticker, right after the refresh time, with their full NWS text, most recent first. Only land *warnings* (flood, winter storm, blizzard, high wind, severe thunderstorm, tornado and so on): no watches, advisories, statements or marine warnings, only newly issued warnings, not updates or extensions, and only warnings that are both issued and end today in the warned area's local time (no multi-day warnings, none for an upcoming day, none "until further notice"). When the ticker starts it shows the ones issued in the last hour; after that, each new one as the NWS issues it (checked every minute). Each warning scrolls by **once** and, if read-aloud is on, is **read once** (in the next reading, even if no games are on). Which ones you've seen is remembered in `~/.live_ticker_warnings.json`, so restarting doesn't repeat them. Turn them off under Display > Show weather warnings; on the TV page add `?warnings=0`.
- **Each loop starts with the time of the last refresh**, e.g. "Updated 11:17:18 PM".
- **Every college football game in Divisions I (FBS and FCS), II and III**, each division as its own group; a game between two divisions (e.g. FCS at FBS) is listed once, under the higher team's division.
- **Every Division I men's and women's college basketball game**, not just the Top 25. AP rankings appear next to ranked teams. College baseball, softball, men's/women's lacrosse and men's hockey are included too.
- **Pro leagues:** NFL, CFL, UFL, NBA, WNBA, MLB, NHL, PLL, MLS, NWSL, the big European soccer leagues, Champions/Europa League and Liga MX.
- **US pro teams are shown by city** (Boston, not Celtics). Where a city has more than one team in the same league, the team name is used instead: Giants/Jets, Chargers/Rams, Yankees/Mets, Cubs/White Sox, Rangers/Islanders, Clippers/Lakers. The list of shared cities is checked against ESPN's team lists each time the app starts, so relocations are picked up automatically.
- **TV / streaming channel** after each score (e.g. `8:28 1st ESPN+`). For FBS and FCS football and men's college basketball, channels come from Matt Sarzyniak's [College Sports on TV](https://www.mattsarzsports.com/), which includes small-conference streams and local stations; the app checks it every 15 minutes. All other sports use ESPN's listings (the national channel when there is one, otherwise the teams' regional channels). Turn it off under Display > Show TV / streaming channel.
- **Near real time.** College football and basketball are polled every 3 seconds while games are live, everything else every 6 seconds, and the app asks ESPN's CDN for a fresh copy each time rather than an up-to-8-second-old cached one. Leagues with nothing live are checked less often until a game is about to start.

## Run it

**Download (no Python needed):** grab `LiveTicker-windows.zip` or `LiveTicker-macos.zip` from this repo's Releases page, unzip, and open.
On macOS the app isn't signed, so the first time right-click it and choose **Open**.

**Or with Python 3.9+** (nothing to install, it uses only the standard library):

```
python live_ticker.py
```

`python live_ticker.py --once` prints the current live list to the terminal (with the refresh time at the top) without opening a window, and also saves it as a web page, `live_scores.html`, in the current folder. Use `--once --html some/other/name.html` to save it somewhere else.

## Read the scores aloud

Right-click the ticker (or click ≡) and check **Read scores aloud every 15 minutes**. It reads the live scores right away, then every 15 minutes, word for word as it appears on the ticker, including channels, except that the team in the lead is read first (for example: "Men's College Basketball. George Mason 78, UMBC 50, 1:41 2nd, ESPN+."). When no games are in progress, the reading is skipped. **Speech volume** (on the same menu, Windows) sets how much the scores stand out over Winamp, Spotify, VLC, browsers and anything else playing: Normal (other apps unchanged), A little / Clearly / Much louder than other apps. While the ticker speaks, it turns the Windows volume up and every other app down by the same amount (so they never get louder than they were), then puts every volume back exactly as it was and checks that it took. The original volumes are saved to `~/.live_ticker_volumes.json` first, so if the ticker is closed mid-reading they're restored the next time it starts (or run `python live_ticker.py --restore-volumes`). The ticker also keeps its own mixer volume at 100%. Default: Clearly louder. **Test it now** plays a short sample. To compare settings, start your music and run `python live_ticker.py --volume-test`: it plays one sentence at each setting and prints what it changed, and any problem is written to `~/.live_ticker.log`. It uses your computer's built-in voice, so nothing extra to install. `python live_ticker.py --speak-test` reads the current scores once.

## Watch it on your TV (GitHub Pages)

`web/index.html` is the same ticker as a web page: same games, order, grouping, names and channels, scrolling the same way across the bottom of the screen. It fetches scores from ESPN itself in your TV's browser, so **your computer doesn't need to be on**.

One-time setup:

1. The repository must be **public** (GitHub Pages on a free account requires it).
2. On GitHub, open the repo's **Settings > Pages**, and under **Build and deployment > Source** choose **GitHub Actions**.
3. Push to `main` (or open the **Actions** tab and run **Web ticker (GitHub Pages)**). After a minute or two the page is at `https://YOUR-USERNAME.github.io/live-ticker/`.

The workflow (`.github/workflows/pages.yml`) also runs every 20 minutes to refresh `channels.json`, today's college football and men's basketball channels from mattsarzsports.com (his site can't be read directly by other web pages, so GitHub fetches it). Other sports' channels come from ESPN, live. GitHub pauses scheduled workflows after 60 days with no commits to the repo; re-enable it on the Actions tab if that happens.

Options, added to the address (combine with `&`):

| Add | To |
|---|---|
| `?size=6` | Text size (percent of screen height; default 4.2) |
| `?speed=100` | Scroll speed (default 70) |
| `?position=top` | Put the bar at the `top`, `middle` or `bottom` (default) |
| `?leagues=college` | Only college football and basketball, or a list like `?leagues=ncaaf,ncaam,nfl` |
| `?tv=0` | Hide channels |

## Start it automatically when you log in

Right-click the ticker (or click ≡) and check **Start automatically when I log in**. Uncheck it to turn it off. On Windows this adds Live Ticker to your startup apps, and it starts without a console window. You can also see or switch it off in **Settings > Apps > Startup**.

From the command line, `python live_ticker.py --startup-on` and `--startup-off` do the same thing.

If you move the project folder later, turn the option off and back on so it points to the new location.

## Using it

| Do this | To |
|---|---|
| Drag anywhere on the bar | Move it |
| Drag the bar's right edge | Resize it |
| Hover over the crawl | Pause it so you can read |
| Double-click a game | Open that game on ESPN |
| Scroll wheel | Speed up / slow down |
| Right-click, or the ≡ button at the right end | Settings menu |
| × button at the right end | Quit |

The settings menu has scroll speed, text size, position (any of the four screen corners) and width, league on/off switches (including a "college football + basketball only" shortcut), team names vs. abbreviations, TV channel on/off, baseball outs/runners on/off, always-on-top, and opacity. Settings and window position are saved to `~/.live_ticker.json`.

**Reading the bar:** the number after LIVE is how many games are in progress. The dot after it is lit while data is fresh (updated in the last 20 seconds) and goes dark if updates stall. A number like #12 before a team is its AP ranking.

## How "time remaining" is estimated

Within each sport, each game's remaining time is converted to **estimated real-world minutes** using typical game lengths: game clock left × that sport's real-time-per-clock-minute ratio, plus any halftime or intermissions still to come. Baseball uses half-innings and outs and soccer uses the running match clock. A college football game at kickoff sorts at about 3 hours 25 minutes; one at halftime at about 1 hour 45 minutes.

## Notes

Scores come from ESPN's public scoreboard feeds; college football and men's basketball channels come from mattsarzsports.com. Neither is an official API, so if either site changes, the app may need an update (scores keep working if the channel lookup fails). It's for personal use.

## Building the downloads

The workflow in `.github/workflows/build.yml` builds the Windows and macOS apps with PyInstaller. Push a version tag (for example `git tag v1.0.0 && git push --tags`) and the builds are attached to a new Release, or run the workflow by hand from the Actions tab.
