# Changelog

All notable changes to this project are documented here.

## [Unreleased]

## [2026-12-30] — OpenRestoPro ERP is on Google Play

### Changed
- OpenRestoPro ERP page: live Play Store link (was "coming soon"), version 2.3.1, changelog, khata / revenue / bill scan features.
- Downloads page: OpenRestoPro ERP added with its Play Store link.
- OpenRestoPro ERP privacy policy: bill scanning (ML Kit on the phone).

## [2026-12-29] — Calc2Pay demo video

### Added
- Calc2Pay page: "Watch the demo" card with the new video.
- App detail pages: `video.wide` sizes the card for 16:9 videos; vertical ones are unchanged.

## [2026-12-29] — Calc2Pay 1.3.1

### Changed
- Calc2Pay page: version 1.3.1, changelog, custom-rates feature, eight new screenshots and new banner.
- Downloads page: Calc2Pay version and notes updated, and the Play Store link now points to the live listing (was "coming soon").

## [2026-12-11] — DotGlow firmware 0.4.6

### Changed
- Web flasher (`/flash/`): DotGlow firmware 0.4.6 (more tries for the clock's update check, and a network report when it fails).

## [2026-12-11] — DotGlow firmware 0.4.5

### Fixed
- Web flasher (`/flash/`): DotGlow firmware 0.4.5 (fixes "Could not reach GitHub (connection refused)" when a clock checks for updates).

## [2026-12-11] — DotGlow firmware 0.4.4

### Changed
- Web flasher (`/flash/`): DotGlow firmware 0.4.4 (a failed update check now says why).

## [2026-12-10] — DotGlow firmware 0.4.3

### Changed
- Web flasher (`/flash/`): DotGlow firmware 0.4.3 (an update-test release: nothing changes on the clock).

## [2026-12-09] — DotGlow firmware 0.4.2

### Changed
- Web flasher (`/flash/`): DotGlow firmware 0.4.2 (a stopped stopwatch goes back to the clock after 30 seconds) and a
  picture of the DotGlow V1 board.

## [2026-11-28] — DotGlow firmware 0.4.1

### Fixed
- Web flasher (`/flash/`): DotGlow firmware 0.4.1 (the app can load the clock settings again).

## [2026-11-26] — DotGlow firmware 0.4.0

### Changed
- Web flasher (`/flash/`): DotGlow firmware 0.4.0 (speaker sounds, alarms, countdown timer).

## [2026-10-26] — DotGlow live on Google Play

### Changed
- DotGlow app page: Play Store button now links to the live listing (`com.electroiot.dotglow`); the closed-testing sign-up card is removed.

## [2026-10-18] — DotGlow 1.0.3

### Changed
- DotGlow app page: version 1.0.3 and its changelog (new Troubleshooting section in the Setup guide: 15 common problems with step-by-step fixes); structured data `softwareVersion` 1.0.3

## [2026-10-08] — DotGlow demo video

### Added
- Optional `video` block in app JSON (`url`, `title`, `thumbnail`) renders a click-to-open "Watch the demo" card on the app page (local thumbnail; nothing is loaded from YouTube until clicked)
- DotGlow: the demo YouTube Short is linked on its page

## [2026-10-09] — Tickglint firmware 1.0.9

### Added
- Four retro clock faces: retro LCD watch (seven segments), nixie tubes, terminal, Pac-Man; app 1.7.0 shows a picture gallery of all 13 faces

## [2026-10-09] — Tickglint firmware 1.0.8

### Added
- Five new clock faces: dot matrix, binary dots, words, big analog dial, time with progress bars (app 1.6.0)

## [2026-10-08] — Tickglint firmware 1.0.7

### Added / fixed
- Scrolling messages from the app (`message` API), 12-hour flip clock shows AM/PM beside the cards, the boot and test screens name the real chip, per-device release folders, OpenSCAD case files

## [2026-10-08] — Tickglint firmware 1.0.6

### Added
- Animated background behind the clock digits (stars, snow, rain, bubbles, fireflies, all in turn): setting "clockBg", app 1.4.0

## [2026-10-08] — Tickglint firmware 1.0.5

### Fixed / added
- The on-clock menu closed at once (time wrap-around); toggling auto rotate now restarts the rotation timer
- 6 new animation effects (snow, fireworks, bouncing clock, ripples, code rain, radar) and a separate screensaver effect

## [2026-10-08] — Tickglint firmware 1.0.4

### Fixed
- Bluetooth replies were cut short on the original ESP32 (the app showed "clock not answering"); replies now go out in small parts with retry. Verified on a real ESP32: live LCD copy, time and Wi-Fi in the app

## [2026-10-08] — Tickglint firmware 1.0.3

### Fixed
- Crash when a phone connected over Bluetooth (BLE host task stack too small); pairing and time sync confirmed on a real ESP32. Images for ESP32-S3, ESP32 and ESP32-C3 rebuilt

## [2026-10-08] — Tickglint firmware 1.0.2

### Changed
- All Tickglint images rebuilt (LCD bus clock 500 kHz: fixes random characters over jumper wires; confirmed on a real ESP32 board)

## [2026-10-08] — Tickglint multi-chip firmware 1.0.1

### Changed
- Tickglint web flasher now installs ESP32-S3, ESP32 and ESP32-C3 images (chip detected automatically); firmware catalog for the app lists all three; fixed a crash when Wi-Fi and Bluetooth start together (Wi-Fi modem sleep)

## [2026-10-07] — Tickglint project and web flasher

### Added
- `projects/tickglint.html` + `public/data/projects/tickglint.json`: Tickglint ESP32-S3 smart clock project page (wiring diagram, PCB, app screenshots)
- `/tickglint/flasher/`: web flasher (ESP Web Tools) for the ESP32-S3 full image; manifest, firmware and `firmware.json` (read by the Android app) in `public/tickglint/`, `guide.json` holds the YouTube video link for the app
- Project page link buttons for `flasher`, `wiring`, `app`, `pcb`, `docs`

## [2026-10-07] — DotGlow web flasher

### Added
- `/flash/`: install DotGlow (ESP32 / ESP32-S3) or the Matrix Clock (ESP8266) from Chrome / Edge with ESP Web Tools; firmware
  + manifests in `public/flash/` (generated by DotGlow-ESP32 `tools/make_web_flasher.py` for each release)
- "Flash firmware (web)" link on the DotGlow app page (`links.flash` in the app JSON), sitemap entry

## [2026-10-05] — DotGlow 1.0.1

### Changed
- DotGlow app page: version 1.0.1 and its changelog (Allow Bluetooth crash fix on fresh installs, scrollable first screen in landscape, ~2 MB download); structured data `softwareVersion` 1.0.1

## [2026-10-04] — Closed testing card

### Added
- Optional `testing` block in app JSON (`googleGroup`, `groupUrl`, `optInUrl`) renders a "Join the closed test" card on the app page
- DotGlow: closed test open to the Google Group devmeettesters@googlegroups.com; 512 px icon at `/assets/images/apps/dotglow/icon.png`

## [2026-10-03] — DotGlow product page

### Added
- DotGlow: LED Matrix Clock app page (`/apps/dotglow.html`), data JSON, images, and legal suite (`/legal/dotglow/`) for the Play Store privacy/terms URLs
- Package `com.electroiot.dotglow` · support `admin@mtpcode.com` · developer MTP Code / Manoranjan (ElectroIoT)
- Android companion for DIY ESP32 / ESP32-S3 + MAX7219 LED matrix clocks: Bluetooth PIN pairing, WiFi setup, live LED previews, stopwatch, Bluetooth firmware updates, USB firmware installer; no account, no ads, no tracking

## [2026-09-10] — Solvexa product page

### Added
- Solvexa app page (`/apps/solvexa.html`), data JSON, and legal suite (`/legal/solvexa/`) for Play Store privacy/terms URLs
- Package `in.mtpcode.solvexa` · support `admin@mtpcode.com` · developer MTP Code / Manoranjan
- Tool-first, no-account, no-login field toolkit for solar installers/electricians: GPS Camera with live overlay, Compass, Angle Meter, Level, ~20 electrical/solar calculators, Guides & Formulas, Hindi + English support — an independent native Kotlin/Compose sibling to Solar Installer Toolkit, not a reskin
- Listing in `public/data/apps/index.json` and `public/sitemap.xml` (APK/Play Store links: coming soon)
- Note: `public/assets/images/apps/solvexa/` (logo/banner/card/gallery) not yet created — same "coming soon" state other recently-added apps started in; add real screenshots before Play Store submission

## [2026-08-13] — Geo Camera & GPS Stamp product page

### Added
- Geo Camera & GPS Stamp app page (`/apps/geo-camera.html`), data JSON, store imagery, and legal suite (`/legal/geo-camera/`) for Play Store privacy/terms URLs
- Package `dev.mtpcode.geocamera` · support `mtpcode.in@gmail.com` · developer MTC Code / Manoranjan
- Listing in `public/data/apps/index.json` and the download center (Play coming soon)

## [2026-08-11] — DocZest 1.0.0 APK

### Added
- DocZest signed release APK (`/downloads/doczest/doczest-1.0.0.apk`, v1.0.0, 60.1 MB) on the download center
- DocZest app page changelog dated **2026-08-11** for the initial release (scan / compress / merge / split / convert, Document Ready, history, share & print, on-device privacy)
- DocZest entry in `public/data/downloads.json`; app JSON download link + status updated (no longer “under construction”)

### Changed
- DocZest: removed “Coming soon” / “Under construction” badges and Play Store coming-soon CTA (APK download is the live release path; Play Store link can be added when the public listing is available)

### Changed
- IDPhotoCraft marketing page now uses real store PNG assets (logo, banner, card, gallery) matching the Denomiq app-page pattern, with docs hub link and updated OG/JSON-LD

### Added (earlier)
- IDPhotoCraft app page (`/apps/idphotocraft.html`), data JSON, SVG assets, and legal suite (`/legal/idphotocraft/`) for Play Store privacy/terms URLs
- DocZest legal page suite (`/legal/doczest/`: privacy, terms, disclaimer, cookie-policy, data-deletion, support) — 5th app to get the standard 6-doc set from Phase 9, generated for the app's Play Store submission
- Phase 1: Project structure, planning docs (CLAUDE.md, TODO.md, ARCHITECTURE.md, README.md)
- Phase 2: Design system — Tailwind theme, Google Fonts, dark mode, base components, page loader, skeletons
- Phase 3: Navigation — header/footer partials, client-side include system, active-link + scroll behavior
- Phase 4: Home page — hero with typing effect, animated stats, featured apps/projects, tech stack, GitHub projects, blog, testimonials, newsletter CTA; realistic JSON content for 4 apps, 5 projects, 3 blog posts
- Phase 5: Apps showcase (listing + detail pages)
- Phase 6: Projects showcase (listing + detail pages)
- Phase 7: Blog (listing, search, detail, related articles)
- Phase 8: Download center
- Phase 9: Legal pages (site-wide + per-app suite of 6 docs x 4 apps)
- Phase 10: SEO (meta/OG/Twitter, JSON-LD, robots.txt, sitemap.xml, manifest, favicons) + about/contact/docs pages
- Phase 11: Performance — lucide icon tree-shaking (JS bundle 685KB → 110KB); moved
  runtime-fetched assets (components, data, downloads, images, icons, manifest) into
  Vite's `public/` dir after a production build revealed they were missing entirely
- Phase 12: GitHub Pages deployment — GitHub Actions workflow, switched Pages source to
  Actions-based build, custom domain configured (mtpcode.com), verified a full
  build+deploy run end-to-end. DNS still needs to be pointed at GitHub by the domain owner.
