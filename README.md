# Time it website

The public website of the Time it iPhone app, served with GitHub Pages.

- `index.html` is the home page: the animated hero, then the score, hours and activity sections. It is one file with its own styles and scripts. Its images are in `assets/` and its weather station data is in `data/`.
- `privacy.html` and `support.html` are the privacy policy and support pages. The App Store listing links to them, so their addresses must not change. They use `style.css`.
- `robots.txt` lets every search engine read the site and points to `sitemap.xml`, which lists the three pages. `assets/og-image.png` is the picture link previews show; it is the finished hero with the name, at 1200 × 630.

## How the home page behaves

These are decisions from 19 and 22 December 2026. Change them in `index.html`.

- **The start.** The animation starts by itself as soon as the hero has drawn its first frame. No scroll is needed.
- **The hold.** On every visit the page ends at the hero until the animation has played and the tagline has landed. The page opens at that moment. Nothing is remembered between visits. During the hold the sections under the hero are already in the page, but cut off under the hero, so there is nothing to scroll into.
- **The pace.** The whole animation takes 5 seconds (`SEQUENCE_SECONDS`). A fast scroll can speed up the first part to twice that pace. From the moment the satellite fires at the app icon (75% of the sequence), the pace is fixed. The pace follows real time, so a slow device does not get a longer animation.
- **The title.** After the tagline lands, the picture rests for a moment, the scene moves aside and the "Time it" title comes in. A down chevron comes in when the title has rested. The page is already open while this happens.
- **The scroll height.** The hero is about two screens tall from the start, so the title's rest position is less than one screen below the top. Once the animation has played it stays played: scrolling back to the top does not replay it.
- **The guided scroll.** On mouse and trackpad screens that are 1000 pixels wide or more, one scroll gesture moves the view one rest position: title (anywhere in the hero), score section, hours section, activity cards. When the view reaches the activity cards the guide ends, and the page scrolls freely until the next reload.
- **Phones and tablets.** They have the hold, then a plain scroll.
- **Motion turned off on the device.** No hold, no guided scroll, and all parts show at once.

## Wording on the home page

These are decisions from 22 December 2026.

- The tab title and the link preview title are "Time it". The link preview text is "Scattered data. Unified signal.".
- The description search engines show is "Time it is a free iPhone app. Rate the 7 days of weather for your own activities.".
- The page heading is "Time it", with no hidden words.
- No text on the home page names the UAE or its weather stations. This includes labels for screen readers.

## Where the app parts on the home page come from

- The activity cards, score ring, week dots and weather readings are drawn in HTML, CSS and SVG inside `index.html`. Their measures come from the section "Website assets" on the page "website layout" of the Figma file "Time it - New (build 14 - 1.0.1)".
- The icons and the phone screen are 2x PNG exports of the same Figma section, in `assets/app/`. The exports are also kept in `~/Desktop/Toolcraft Tools/Exports/time-it-site/` on the Mac.
- The hero's two libraries are copies on this site, in `assets/vendor/`, each with its licence: MapLibre GL 4.7.1 and three.js 0.160.0, from npm. They are byte for byte the files the page used to load from unpkg.com and cdn.jsdelivr.net. Keep these versions: the dot field reads a part of MapLibre that is not public. The map tiles and fonts still come from OpenFreeMap.
- The App Store links go to `https://apps.apple.com/app/time-it-activity-weather/id6803156468`.

## Domain

The site is served at https://timeit.ae. The old address, `1mposer.github.io/time-it-site`, redirects to it.

- **Registrar:** AEserver (my.aeserver.com). Registered on 19 December 2026. Renewal is due on 19 December 2027, at AED 145 each year. Auto Renew is on.
- **DNS:** managed at AEserver, on the registrar's own nameservers.
  - Four `A` records for `timeit.ae`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. These are the GitHub Pages servers.
  - One `CNAME` record: `www.timeit.ae` points at `1mposer.github.io`.
- **GitHub Pages:** the `CNAME` file in this repo holds the name `timeit.ae`. Do not delete it, or the site goes back to the old address. HTTPS is forced, and GitHub renews the certificate.
- **Email:** AEserver includes email forwarding for the domain. No address is set up yet.

To move the site to a different host, change the DNS records first. Then remove the `CNAME` file.
