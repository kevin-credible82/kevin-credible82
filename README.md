# Kevin Ramlal

**IT support / showroom coordinator in Queens, NYC — I build the tools my workplace and hobbies were missing.**

I'm the Showroom Coordinator at Berenstein Textiles (Manhattan showroom + Deer Park warehouse), and in practice I'm also the person coworkers call when printers, PCs, and the network misbehave. I'm studying for CompTIA A+ (Core 1 + Core 2) and moving toward IT support / help desk work. Everything below is shipped, installed, and used daily — by me, my coworkers, or my bike.

**How I build:** AI-assisted, said plainly. I pair with AI tools to write code, but the work is mine to explain end to end: I define the problem, capture the data, test on real hardware, read the logs, and iterate until it works. The proof is below — working apps, fixed infrastructure, and write-ups of what broke along the way.

---

## Featured projects

### 🏍️ [ILS Controller](https://github.com/kevin-credible82/ils-controller) — resurrecting abandoned hardware
- **Problem:** My Yamaha R6's custom Bluetooth DRL/turn-signal controller only had an iOS app (ILS: Connect). It was removed from the App Store in November 2026, and I use Android — the lights were about to become uncontrollable.
- **Built:** Captured the controller's Bluetooth protocol by cloning it with a capture app and recording what the iOS app sent, then rebuilt the whole controller for Android (pure Java, BLE/Nordic UART, plaintext command framing documented in `PROTOCOL.md`).
- **Broke:** First on-bike test, colors worked but demo/visualizer controls did nothing.
- **Fixed:** The firmware ignores section writes sent from the wrong mode — the iOS app always sent a mode frame first. I added a frame queue that sequences mode → settle → command for every tap.
- **Result:** v1.5.1 running on the bike: hue + RGBW channel sliders, brightness the iOS app hid, save-as-custom colors, a rainbow show-off cycle, dark/light themes. APK + source published for the next stranded owner.

### 🖨️ Workplace IT — two-site printing over Tailscale
- **Problem:** Two sites (Manhattan showroom, Deer Park warehouse) couldn't print to each other's printers, and the QuickBooks server runs an OS too old for modern VPN clients.
- **Built:** Tailscale with subnet routing so each site reaches the other's printer network; for the legacy server, a printer queue shared from a modern workstation it can already reach, with the correct driver pre-installed on the server.
- **Broke:** Windows kept flipping printer queues to WSD/IPP ports, taking printers offline; removing and re-adding a queue hit a missing-driver wall.
- **Fixed:** Switch the port in place to Standard TCP/IP with the printer's IP instead of removing the queue. Verified with real prints, not test pages.
- **Result:** Both sites print cross-site, QuickBooks prints to the showroom, and there's a cheat sheet so the fix survives me being out.

### 🔔 [Aetheryte Alerts](https://github.com/kevin-credible82/aetheryte-alerts) — FFXIV event & maintenance reminders
- **Problem:** The official companion app wants a paid subscription on top of the game subscription, and still doesn't remind you before maintenance or events end.
- **Built:** Android app (pure Java, zero dependencies) pulling Lodestone news/event feeds with offline cache, reset countdowns, Gold Saucer timers, a character viewer using public Lodestone data, and exact-alarm notifications with per-category toggles. No subscription — light ads + one-time Pro planned.
- **Broke:** Guessed event URLs 404'd, card taps opened banner images instead of pages, a merch post got classified as an event, and the first maintenance alert fired 12 minutes late.
- **Fixed:** Verified URLs, correct feed link parsing, stricter classification, and `SCHEDULE_EXACT_ALARM` with an in-app armed-alerts list so users can confirm what's scheduled.
- **Result:** v1.7.1 in daily use; headed to the Play Store. Unofficial fan app, no game assets.

### 📚 [A+ Trainer](https://github.com/kevin-credible82/a-plus-trainer) — CompTIA A+ study app
- **Problem:** My A+ study book is heavy and hard to read on the train. I know computers hands-on; terminology is the gap.
- **Built:** Fully offline Android app: 126 original practice questions across all 9 A+ domains with terminology-teaching explanations, 88 flashcards, a timed 90-question exam simulation with flag-for-review, and per-domain stats with a study streak.
- **Broke:** Nothing yet — v1.0 shipped 2026-12-22 and I'm its first tester, one train ride at a time.
- **Result:** Train rides are study sessions. Same engine will power Network+/Security+ versions; no-subscription like everything I build.

### 🎮 Game automation / C# tooling — [Gate Brawlers](https://github.com/kevin-credible82/GateBrawlers) & Tataru's Assistant
- **Problem:** FFXIV's Gold Saucer mini-games and everyday cleanup tasks (hunt logs, etc.) are repetitive; existing tools ignore them or charge subscriptions.
- **Built:** Free C# BotBases for RebornBuddy. Gate Brawlers automates Gold Saucer GATEs; Tataru's Assistant handles everyday cleanup, tested module by module (hunt logs at 62/62 for one class, others in progress).
- **Broke:** Plenty — compiler errors, gearset-switch failures, wrong hunt data that had the bot targeting already-completed marks.
- **Fixed:** Log-driven debugging: read the run log, name what it proves, audit IDs/sub-order/completion reads before the next test, recheck completion every tick instead of caching.
- **Result:** Tools other players actually use, built on the platform's public API — no borrowed navmesh or data. (Tataru's Assistant source isn't published; it sits next to third-party reference data.)

---

## Skills
- **IT support:** Windows troubleshooting, printer/network setup, Tailscale/VPN routing, legacy-system workarounds, user support & documentation (cheat sheets people actually use)
- **Building:** Java/Android (pure Java, manual aapt2/javac/d8 builds, no Gradle), C#, Bluetooth LE protocol capture & reverse engineering, REST/feed parsing, offline-first app design
- **Currently:** CompTIA A+ (Core 1 + Core 2) in progress
- **Also:** showroom operations, customer service, photography/videography, motorcycles

## Contact
- GitHub: [@kevin-credible82](https://github.com/kevin-credible82)
- Queens, New York
