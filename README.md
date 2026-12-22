# Yost Storage

A lightweight static website hosted at [ryost.us](https://ryost.us). It has no build
step, runtime dependencies, frameworks, or third-party scripts. Pages are plain HTML,
CSS, and JavaScript; the landing page additionally loads local responsive image assets.

## Pages

- `index.html` — **The Pack.** Landing page: a logo that swaps itself at sunrise and
  sunset, grouped navigation, a large digital clock, a pop-up calculator, a timer/alarm, and the **RLTW!**
  signoff.
- `dashboards/index.html` — Lab results dashboard, with TitanLog training history at
  `dashboards/titanlog.html`. Both are publicly hosted and include noindex metadata.
- `PAWS_Training_Manual.html` — PAWS Service Dog Training Manual. Sticky header with
  live search and tab filtering, a sidebar table of contents, and session logs.
- `zsh_terminal_colorization_guide.html` — Walkthrough for switching to Zsh and
  colorizing the macOS Terminal prompt.
- `claude-engineering-prompts.html` — Reusable prompts for Claude engineering work.
- `multi_platform_deployment_guide.html` — Deployment guidance across supported
  platforms.

## Landing page

All navigation links open in a new tab.
Apps & projects sits on the left of the screen; Dashboards, Tools, and Guides sit on
the right, with the logo and clock centered between them. Set Alarm
and Calculator open panels on the current page.

### Daylight logo swap

The logo follows the sun rather than a fixed clock time. Interface colors follow
the system light/dark preference independently of the artwork:

| | Logo |
|---|---|
| Day | `HandlerPath_Gators-512.webp` / `HandlerPath_Gators-1024.webp` |
| Night | `gitlabrador-512.webp` / `gitlabrador-784.webp`, with a white ring around the mark |

The sun's altitude is computed in-page from the NOAA solar-position formulas using the
viewer's clock and time zone — no API call, no geolocation prompt, no network round
trip. Sunrise/sunset is taken at −0.833°, which puts the sun's upper limb on the
horizon with refraction included. It re-checks every minute and whenever the tab
regains focus.

Latitude is inferred from the IANA time zone and longitude from the standard-time UTC
offset (DST excluded, since that tracks longitude better). To pin the whole site to one
location's sun instead, set `LAT` and `LON` to fixed numbers near the top of `assets/js/daylight-selection.js`.

### Clock

Hours and minutes only, rendered in the viewer's own locale and time zone so it matches
whatever their system clock shows. It re-arms on the exact next minute boundary rather
than on a fixed interval, so it flips at `:00` and stays in step after the machine
sleeps or the clock changes.

### Timer / alarm

Opened as a popup on the current page from **Set Alarm** in the menu. The saved list
supports multiple independent alarms and timers. Choose **+ Add alarm** to create an
entry, select an entry to edit it, or use its **Delete** button to remove it. Each entry
has its own time, sound setting, and controls. Two modes are available:

- **Timer** — hours/minutes/seconds, plus 1, 5, 10, 25, 30 minute and 1 hour presets.
- **Alarm** — a wall-clock time; a time already past today rolls to tomorrow.

Controls are **Set** (arms it; reads *Resume* after a Stop, or *Save changes* when
editing a running entry), **Stop** (banks the remaining time so Resume picks up exactly where it left off — on a wall-clock alarm
there is nothing to resume into, so Stop disarms it), **Reset** (back to the configured
duration, disarmed), and **Turn Off** (silences a ringing alarm).

When it fires, a full-screen overlay enlarges the current logo and flashes the
background white ↔ yellow. It picks up whichever logo is live, so it flashes the night
mark after dark. The flash runs at ~1.4 Hz — deliberately under the 3 Hz WCAG 2.3.1
photosensitive-seizure threshold — and `prefers-reduced-motion` gets a steady yellow
instead. Ringing self-stops after five minutes. A repeating WebAudio beep is on by
default and can be switched off in the panel.

Changing a running entry's time and choosing **Save changes** reschedules that entry.
Editing, stopping, resetting, or deleting one entry leaves the others running. The
status badge shows the next deadline and the number of additional active entries.
Overlapping alarms share the ringing overlay; **Turn Off** on that overlay dismisses
all currently ringing entries while future deadlines continue.

State persists as a versioned collection in `localStorage` under `handlerpath.alarm`.
Existing single-alarm records migrate automatically, preserving their deadline and
sound preference. A deadline missed while the tab was closed still rings if it came due in the last five minutes; anything staler is
dropped silently. Deadlines are stored as absolute timestamps rather than accumulated
intervals, so a throttled background tab or a sleeping laptop cannot drift the count.
The visible countdown updates once per second and skips DOM rendering while the page is
hidden.

### Calculator

Opened from **Calc**, the final item in the landing-page menu. The calculator is a
non-modal dialog kept outside the document's main layout: while closed it is not
rendered and cannot move or resize the logo, navigation, footer, or other content. It
appears to the left on wide desktop windows and as a centered overlay at widths
of 1800px or less, where it would otherwise cover the left menu. Its height is bounded and scrolls in short windows.

Enter activates the focused button; arithmetic shortcuts apply within the calculator,
and Escape dismisses it.

The calculator supports addition, subtraction, multiplication, division, percentages,
sign changes, decimals, clearing, and keyboard input. **Calc** toggles it, the close
button or Escape dismisses it, and focus returns to the menu control. Division by zero
reports an error without executing arbitrary expressions or using `eval`.

## PAWS manual search

Search is performed locally across all manual cards. Each card's normalized text is
cached once, input work is coalesced and split into cancellable animation-frame batches, and matching text is
highlighted with DOM nodes rather than injected HTML. Clearing a query unwraps the
highlights without rebuilding card contents, preserving listeners and avoiding retained
copies of every card's markup.

## Navigation

The landing-page menu links to:

- Home
- PAWS Training Manual
- [Yost Group](https://www.yost.group/index.html)
- [Apps](https://www.yost.group/apps/apps.html)
- [TitanLog](https://www.yost.group/apps/titanlog/titanlog.html)
- [YostNotes](https://www.yost.group/apps/yostnotes_app.html)
- [YostNotes App](https://app.yostnotes.com/)
- [Yostprompter](https://yostprompter.com)
- [The Gateway](https://www.yost.group/apps/gateway_app.html)
- [The Sheepdog](https://thesheepdog.net/)
- [Citadel Money](https://app.citadel-map.com)
- [Ballot](https://runballot.com/)
- [Team Space](https://app.rakazo.com/app/cmvlnokuptm1ik3n73y5fsxmg)
- [GitHub](https://github.com/rlyost)
- Zsh Color Guide
- Claude Engineering Prompts
- Multi-Platform Deployment Guide
- Set Alarm — opens the timer/alarm panel on the page rather than navigating
- Calc — opens the calculator beside the logo

## Responsive behaviour

All pages carry a viewport meta tag and are laid out fluidly.

- **Landing page** — a three-column grid puts the Apps & projects menu on the left, the
  mark/clock in the center, and the remaining groups on the right. Each menu scrolls
  within a bounded region on desktop if the window is too short for it. At 960px or
  less, or heights of 640px or less, the page scrolls normally and the two menus stay
  side by side between the logo and the clock. Navigation and standalone controls have
  at least 44px hit heights. The calculator centers at 1800px or less and stays within
  the viewport.
- **PAWS manual** — breakpoints at 860px (sidebar collapses, topbar wraps) and 560px.
  The main grid track can shrink; tables sit in `.tablewrap` scroll containers so
  wide tables do not widen the page. View buttons expose their selected state.
  Search reports matches in the current view and provides a Clear Search action. Off-screen cards use `content-visibility: auto` to
  defer rendering work. A print stylesheet strips the chrome.
- **Zsh guide** — breakpoint at 640px. The sample prompt is unbreakable monospace, so it
  scrolls in place rather than widening the page.

## Assets

| File | Used by |
|---|---|
| `HandlerPath_Gators-512.webp`, `HandlerPath_Gators-1024.webp` | responsive daytime logo |
| `gitlabrador-512.webp`, `gitlabrador-784.webp` | responsive night logo and alarm flash |
| `favicon-64.png` | right-sized landing page favicon |
| `HandlerPath_Gators.webp`, `gitlabrador.webp`, `favicon.png` | retained source assets |
| `gitlabrador.jpg` | currently unreferenced |

The PAWS manual loads its hero from the versioned PNG in `assets/images`.
Distribute that directory together with the HTML and scripts.

## Performance

- Solar selection runs in the head and preloads only the selected responsive logo.
  The other logo is fetched only if the daylight state changes.
- Responsive `srcset` candidates prevent small screens from decoding oversized images.
- The production favicon is 64 × 64 and approximately 4 KB; the original source is
  retained for future asset generation.
- Image dimensions are assigned before each logo source, preventing layout shift.
- Static system font stacks avoid font downloads and layout changes.
- The PAWS manual defers off-screen card rendering and avoids whole-card HTML cloning
  during search.

A local Chrome performance trace is useful for regression testing, but its timings are
machine-dependent. Validate deployed performance separately because CDN latency, cache
headers, compression, and connection conditions are not represented by a local file
load.

## Local preview

No build step is required. Open `index.html` directly in a browser, or serve the
directory locally:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Dashboards

The homepage **Dashboard** menu opens `/dashboards/index.html`; the TitanLog view is
`/dashboards/titanlog.html`. All styles, scripts, and data required by these pages live
in `dashboards/`, so GitHub Pages can serve them directly without a build step.
Both pages link to the Utilities dashboard.

The lab dashboard contains 75 markers and 522 measurements. TitanLog contains the
December 20, 2026 workout backup: 175 completed sessions,
plus exercise progress, saved record entries, body data, and templates. Their data
files are part of this public repository and site, as explicitly approved by the owner.

The lab dashboard uses a generic title and CSV filename. Its data and importer omit
personal identity, the original workbook filename, and its file fingerprint; lab
values, collection dates, lab labels, reference ranges, and source cells are retained.

Both dashboard pages retain `noindex, nofollow` meta tags. GitHub Pages does not apply
Cloudflare `_headers` rules; the local draft's `_headers` file is not deployed here.
No indexing directive is used as an access restriction.

Run `node --test tests/*.test.cjs tests/dashboards/*.test.cjs` for the complete Node
suite. `tests/dashboards/` also contains browser checks for both dashboard views.
To refresh the supplied data, run the matching importer, then review and commit the
generated data file:

```sh
python3 scripts/dashboards/extract_workbook.py /absolute/path/to/workbook.xlsx
python3 scripts/dashboards/extract_titanlog.py /absolute/path/to/titanlog-backup.json
```

Original input documents, local Sites configuration, and the private draft repository
are not needed to serve the public dashboards.

## Deployment

Served as a static site; the `CNAME` file configures the custom domain as `ryost.us`.
For high-traffic deployment, serve HTML with Brotli compression and a short revalidation
window. Serve versioned images with a long-lived immutable cache policy through a global
CDN. When replacing an asset in place, change its filename or shorten its cache lifetime
until all pages reference the new version.

## Code organization

Browser behavior lives in `assets/js/`: `daylight.js`, `clock.js`,
`calculator.js`, `alarm.js`, and `manual.js`. The clock and alarm share
`time.js`, which must load before either consumer. `alarm-state.js` supplies
pure transitions and decoding and must load before `alarm.js`. `daylight-selection.js` runs in the head to preload the selected image; the other
feature scripts load after the elements they use. They are classic
scripts so opening the site directly from disk continues to work. Deploy the
`assets` directory together with the HTML. Styling stays within each page.

See [the architecture review](docs/architecture-review.md) for data flows,
prioritized risks, and the next refactoring steps.

## Regression tests

Run `node --test tests/*.test.cjs` from this directory (Node.js required
only for tests). No packages or build step are needed. Tests use controlled
browser boundaries; native dialog and audio behavior still need browser checks.

Malformed saved alarm records now fall back atomically to the default idle
five-minute timer. Valid legacy records migrate to the collection format. Selecting a
preset cancels the current countdown or ringing and leaves its duration ready
for Set.

The manual controller owns its search metadata privately. Its index represents
static card content and is unaffected by highlight markup. If dynamic card
editing is introduced, rebuild that metadata before the next search. Page
styles and visibility listeners remain local to their distinct page/feature
behaviors.

Alarm ticks update the status badge and an open dialog's countdown, leaving
configuration controls alone until state changes. Alarms remain independent
across tabs. Browser closure/suspension can delay delivery; absolute deadlines
allow catch-up when execution resumes, not guaranteed background notifications.

See the architecture review for local performance measurements and verified
production compression/cache headers. Those checks do not predict deployed
Core Web Vitals after these changes.

For repeatable real-browser checks, serve this directory with
`python3 -m http.server 8000`, then open
<http://localhost:8000/tests/browser.html> and choose **Run tests**. Use a
separate local preview tab; the harness runs a muted timer and restores the
previous local alarm record when finished. It checks dialogs,
focus, calculator input, alarm reload/ringing, and manual search/tab behavior.
Choose **Run print tests** to check recipe and shopping-list print previews on both recipe pages
at mobile width, including browsers that ignore, reject, or lack programmatic printing.
The Node suite includes calculator behavior and pure alarm-state tests.

## Accessible appearance and charts

The homepage, manual, lab/training dashboards, and utilities dashboard use system
light/dark appearance. Supporting text and status colors have accessible contrast;
CSS role colors preserve each page's visual character. Typography scales with browser
text settings, layouts reflow at larger sizes, and keyboard focus is visible.
The manual respects reduced motion and reduced transparency; dashboard modal backdrops
also have a reduced-transparency fallback.

Utility charts include named SVGs, descriptions, and expandable tables with all source
values. Winter and summer series use solid/dashed lines as well as color. Wide utility
tables scroll within their cards. Lab chart points retain keyboard labels and have
larger invisible pointer targets that scale with the rendered plot.

See [the design audit](docs/apple-design-audit.md) for the original findings and
[the fixes and validation](docs/apple-design-fixes.md) for the implementation results.
