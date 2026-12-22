# Implementation spec — website: a shorter hold, the libraries on our own host, and search

> **Status, 22 December 2026: done and live on timeit.ae.** This file is kept as a record of the work, not as the standard. The README holds what is true now. Three things in part C were changed after the work:
> - The draft title and the draft description in C1 were not kept. The title is "Time it" and the description uses the page's own words.
> - The heading in C2 is "Time it" only. It has no hidden words about what the app does.
> - No text on the home page names the UAE or its weather stations.

> Written 2026-12-22 from the owner's rulings of the same day, after the search and speed audit of https://timeit.ae.
> **Repo:** [`1mposer/time-it-site`](https://github.com/1mposer/time-it-site), this repo. All the work is here. The app repo `1mposer/time-it` is not part of it: do not read from it or write to it.
> **Base branch:** `claude/subtract-first` (it removes the `noindex` line and the two old preview folders, and holds this spec). If it has been merged, branch from `main`.
> **This file is public once it is on `main`:** GitHub Pages serves every file of `main`. The owner decides before the merge whether it stays.
> **Before any markup or words:** load the `web-taste` skill and follow it.
> **Do not push to `main`.** `main` is the live site. Push a branch and report; the owner decides when it goes live.
> **Order:** part A, then part B, then part C. One commit for each part. Commit subjects follow the site repo's form: `Home page: <what is now true>`.

---

## 0. Words used here

- **Sequence:** the hero animation, from the flat map to the tagline landing. In code its progress is `x`, from 0 to 1.
- **Hold:** the time during which the page ends at the hero. In code: the class `locked` on `<html>`, set by `setLock()`, which hides everything under the hero with `display: none`.
- **Open:** the moment the sections under the hero exist (`pageReleased` becomes true, the class `page-open` is set).

## 1. What is true today (read the code before changing it)

- The sequence starts only when the visitor scrolls (`goal = t > .02 ? 1 : 0` in the `play` and `adaptive` drivers). A visitor who does not scroll sees the flat map and the word "SCROLL" for ever.
- The sequence takes 9 seconds (`AUTHORED_RATE = 1 / 9`, and `1 / 9` again inside the drivers). A fast scroll can run the part before `FIRE_START` (0.75) at up to twice that pace.
- After the tagline lands (`x >= .985`, `finishedOnce`), the page stays closed. The scene rests (`PAN_REST_SECONDS`), the title pans in, and the chevron waits (`CUE_DELAY_SECONDS`). Only then does `pan()` set `pageReleased`. This adds about 2 seconds.
- The hero is 800vh tall (`len = 8`). The scroll position chooses nothing once the clock runs, but the visitor still has to travel that height.
- Measured in the audit, scrolling without a pause: the page opened after about 9 seconds on a phone, 15 on a tablet and 18 on a desktop with a mouse wheel.
- With motion turned off on the device there is no hold. That stays as it is.

## 2. Part A — the shorter hold

**Owner's ruling:** keep the rule that nobody scrolls past an unfinished sequence. Shorten it three ways.

1. **The sequence starts by itself** when the hero is ready (the first frame has been drawn). No scroll is needed.
2. **The sequence takes about 5 seconds** in place of 9. Keep the proportions of its chapters. Keep the rule that the part from `FIRE_START` plays at the authored pace, and that a fast scroll may speed up the part before it to at most twice the pace. Put the duration in one named constant; today the number 9 is written in three places.
3. **The page opens the moment the tagline lands** (`finishedOnce`). The rest, the title pan and the chevron keep their look and their timing, but they no longer keep the page closed.

**Target:** from the hero's first frame to the open page, 5.5 seconds or less with no input at all, on a phone and on a desktop.

### The part that needs design: the scroll height

Once the sequence plays on the clock from the top of the page, 800vh of scroll height has no purpose. A visitor who watched the sequence without scrolling must not then scroll through eight empty screens.

- Requirement: after the sequence has finished, the title rest position is at most one screen of scroll below where the visitor is.
- Requirement: the change must not move anything on screen (layout shift stays 0), also when the visitor did scroll during the sequence.
- The existing `applyLen()` and `measureScroll()` already resize the hero when the pan stretch is added; start there. The desktop guided scroll reads rest positions from the layout, so check it after the change.
- If two designs meet the requirements, take the one that removes more code. If none does, stop and report the choices to the owner. Do not add a second mechanism to repair the first.

### What must still be true after part A

- The sequence cannot be scrolled past before it finishes, on every visit. Nothing is remembered between visits.
- Scrolling back to the top after the page has opened does not replay the sequence and does not close the page. (Today the drivers rewind at the top; with a clock start that would loop.) The debug bar's "replay" still works.
- `?hold=0`, `?len=`, `?driver=` and the debug bar keep working.
- Motion turned off: unchanged (no hold, the still, all parts shown).
- The failure path is unchanged: if a library, WebGL or the data fails, the page shows the finished still and is fully open.
- The README section "How the home page behaves" is rewritten to state the new behaviour. Its sentence about the title having to land and rest before the page opens is no longer true.

## 3. Part B — the libraries and the first second

**Owner's ruling:** measure first. The audit's speed reason for a static poster did not hold up against its own numbers: the hero was ready 1.5 to 2.5 seconds after load on a slow phone profile, and the hold was 9 to 18 seconds. The page also already has a finished still, which is the default without the class `js`.

### B1. Measure (before any change in part B)

Measure the **gap**: the time from navigation start to the hero's first drawn frame (`window.__timeitReady`, or the first call of `frame()`), during which the screen shows only the dark ground and "SCROLL".

- On the built branch after part A, with the real hosts (`unpkg.com`, `cdn.jsdelivr.net`, `tiles.openfreemap.org`). If the container's network refuses them, say so at once; do not substitute local copies for this measurement, because the hosts are what is being measured.
- Two profiles: desktop 1440×900 unthrottled, and a phone at 390×844 with 150 ms latency, 1.6 Mbps and CPU slowed 4 times. Cold cache. Ten runs each. Report the median and the worst run, and how much of the gap each host accounts for.

### B2. Self-host the two libraries (do this whatever B1 shows)

The reason is reliability, not speed: each outside host is one more thing whose failure swaps the hero for the still.

- Copy `maplibre-gl@4.7.1` (`dist/maplibre-gl.js`, `dist/maplibre-gl.css`) and `three@0.160.0` (`build/three.module.min.js`) into `assets/vendor/`, with each package's licence file. Do not change the versions: the dot field reads `map.transform.pixelMatrix`, which is not public API.
- Check that the sha384 of each copied file equals the `integrity` value in `index.html` today. If one differs, stop.
- Point the stylesheet, the script, the import map and the `modulepreload` at the local files. Remove the two `preconnect` lines and the now needless `integrity` and `crossorigin` attributes.
- The map tiles and fonts stay on OpenFreeMap.
- Read `privacy.html`. If it names the hosts a visitor's browser contacts, correct the list. Do not change the page's address.
- Measure the gap again, same method, and report before and after.

### B3. Cover the gap only if the measurement asks for it

- If the median gap on the phone profile after B2 is **1.0 second or less**: do nothing more. Report the number.
- If it is **more than 1.0 second**: show the existing still until the hero's first frame is ready, in place of the dark screen. Reuse the still that the page already has; today the inline script in `<head>` hides it by adding `js` at once. The handover from still to live scene must not flash or shift.
- **Do not make a new poster image.** If the existing still cannot be reused, stop and report what would be needed.

## 4. Part C — what Google and link previews read

**Owner's ruling (2026-12-22):** this is in scope. Every word a visitor or a searcher can read is a draft until the owner approves it: list all new wording in the report, old beside new.

### C1. The home page's head

- **Title:** says the name and what the app does. Draft: `Time it – the best hours for your outdoor activities | Free iPhone app`.
- **Description:** what the app does for the reader, not where its data comes from. Draft: `Time it rates the next 7 days of weather for cycling, running, fishing, stargazing or any activity you create, and shows your best hours. Free on iPhone.`
- **Link preview** (`og:title`, `og:description`, `og:site_name`, `og:url`, `og:type`): in step with the title and description. Today `og:description` is `Scattered data. Unified signal.`; the full stops left the tagline under WB-007 and must not stay here.
- **Preview picture:** one image of 1200 × 630, made from the finished hero still with the name on it, at `assets/og-image.png`, with `og:image`, its width and height, and `twitter:card` set to `summary_large_image`. Show the picture in the report.
- **App Store banner in Safari:** `<meta name="apple-itunes-app" content="app-id=6803156468">`.
- **Structured data:** one JSON-LD block with a `WebSite` and a `MobileApplication` (name, `operatingSystem` iOS, `applicationCategory`, the App Store address, the icon, an offer at price 0). No ratings: the app has none to show.
- The canonical link stays `https://timeit.ae/`.

### C2. The heading and the hidden sections

- Today the `h1` is the tagline, its words sit in `aria-hidden` spans, and it is invisible until the sequence has played. "Time it" is an `h2`. Make the name with what the app does the page's `h1`, and the tagline a plain paragraph. Nothing may look different on screen.
- Today the sections under the hero are `display: none` during the hold, so a renderer that never scrolls may not count them. After part A the hold is short, but a snapshot can still fall inside it. Requirement: at any moment of a visit with scripting on, the text of the score, hours and activity sections is in the page and not `display: none`. The hold must keep the visitor at the hero by another means. This touches part A's mechanism, so design the two together.
- Without scripting, all the text is already in the page. Keep that true.

### C3. The other two pages

- Titles: `Privacy Policy – Time it` and `Support – Time it`. One description line each. A canonical link to the page's own address with `.html`.
- Their addresses and their content do not change: the App Store listing links to them.

### C4. Two new files

- `robots.txt`: all crawlers allowed, and the line `Sitemap: https://timeit.ae/sitemap.xml`.
- `sitemap.xml`: the three pages, by the addresses above.

## 4a. Not in this spec

- New pages (activity pages, a blog), questions-and-answers markup, a page for missing addresses, pages in Arabic.
- The idle render loop, image formats, the guided scroll's design, the footer.
- Any change to the wording inside `privacy.html` or `support.html` beyond the correction in B2.
- Steps only the owner can take: Google Search Console, Bing, the address on the App Store listing.

## 5. How to check the work

Serve the repo locally and drive it with the installed Playwright. For each of 390×844 (touch), 820×1180 (touch) and 1440×900 (mouse):

| Check | Passes when |
|---|---|
| No input after load | The sequence plays and the page is open 5.5 seconds or less after the hero's first frame |
| Fast scroll from the first moment | The sections cannot be reached before the tagline has landed |
| After the sequence, no scroll during it | The title rests within one screen of scroll |
| Scroll to the top after the page opened | The sequence does not replay; the page stays open |
| Layout shift across the whole visit | 0 |
| Motion turned off | No hold, the still, all sections shown, as before |
| A library request blocked | The still shows and the page is fully open |
| Desktop guided scroll | One gesture moves one rest position: title, score, hours, activity cards |
| Scripting on, no input, read at 0.5 s, 2 s and 8 s after load | The section texts are in the page and none is `display: none`; exactly one `h1`, and it holds the name |
| Before and after screenshots of every rest position | No visible difference from part C |
| `robots.txt`, `sitemap.xml`, the JSON-LD block | Each parses; every address in them answers 200 locally |
| Head of each of the three pages | A title, a description and a canonical link, none shared between pages |

Take a screenshot of each rest position at each size, at `deviceScaleFactor: 2`, and look at them.

## 6. What to report

- The timings table: before (from this spec's section 1), after part A, after part B.
- The B1 and B2 gap numbers, and the B3 decision with its reason.
- The design chosen for the scroll height, in two or three sentences, and what it removed.
- Each row of the section 5 table as passed or failed, with the measured value.
- Every new or changed word a visitor or a searcher can read, old beside new, for the owner's approval, and the preview picture.
- Anything this spec got wrong about the code.
