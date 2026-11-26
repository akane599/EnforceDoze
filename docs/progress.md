# Progress

One short summary per phase gate (SPEC 0.5). Evidence links point into the repository or CI.

## P0 Fork and baseline — gate passed 2026-11-07

Gate: upstream builds; the section 2 audit is confirmed or corrected with real results; CI green.

Done:
- Fork `akane599/EnforceDoze` (it already existed); `origin` / `upstream` remotes; annotated tag
  `upstream-baseline` on `a5b7c4a` (1.10.2, versionCode 86); `main` starts there. The fork's earlier
  `master` work was left untouched (ADR 0002) and later deleted at the owner's request (ADR 0006).
- Upstream built unchanged: `assembleDebug` in 54 s with JDK 17. Its unit test never compiled and
  its lint failed (2 errors, 157 warnings): JUnit added and findings frozen in a baseline
  (`2b3c43c`, ADR 0003).
- Upstream run on the API 37 emulator: installs, cold start 565 ms, no crash
  (`docs/evidence/p0/upstream-main-api37.png`). Without root or Shizuku it applies nothing at screen
  off yet logs "Entering Doze" (SELinux denies `device_config`; bare sensor `restrict` is rejected).
- SPEC 2 audit from source plus API 35, 36 and 37 emulator runs: `docs/upstream-audit.md`, with the
  41-row feature parity table. Spec statements that did not hold are corrected through ADR 0004
  (non-root path, sensor `restrict` needs a package, wakelock-timed delay, LOCATING skipped on API
  36–37, Shizuku 13.1.5 still current, `cmd deviceidle motion` for motion tests).
- Fixtures: raw `deviceidle`, `sensorservice`, events and battery-history dumps with full Doze walks
  for API 35, 36 and 37 (`fixtures/`, `tools/fixtures/capture.sh`).
- CI skeleton on GitHub Actions, SHA-pinned: build, unit tests, lint against the baseline, no
  INTERNET in the merged manifest (ADR 0003).
- `AGENTS.md` / `CLAUDE.md`, `PRODUCT.md`, `DESIGN.md` seed (ADR 0005), `NOTICE`, ADRs 0001–0005,
  `docs/questions.md`.

Gate evidence:
- Upstream builds: local log above; CI `Assemble debug`.
- Audit: `docs/upstream-audit.md` §1–4, ADR 0004.
- CI green: first run 2 min 45 s (https://github.com/akane599/EnforceDoze/actions/runs/42409805787);
  last P0 docs commit green (https://github.com/akane599/EnforceDoze/actions/runs/42410544244).

Carried over to P1:
- App id `io.github.akane599.enforcedoze`, `minSdk 34`, `compileSdk`/`targetSdk` 37, JDK 21
  (SPEC 3.1, 12.2).
- Shizuku on the emulator, the Android 17 authorization question (#2180) and its ADR.
- In-app T1 probes (the `run-as` results in the audit §4.2 are indicative only).

## P1 Privilege — gate passed 2026-11-08

Gate: worker contract tests pass on API 37; tier detection is correct with no privilege, Shizuku
and root.

Done:
- Toolchain moved to Gradle 9.9, AGP 9.5, JDK 21, `compileSdk`/`targetSdk` 37, `minSdk` 34 and the
  fork's app id (ADR 0007). Phone dumps became redacted One UI 9 fixtures (ADR 0008).
- Modules (ADR 0009): `:core:parse` (pure-JVM parsers for `deviceidle`, `sensorservice`,
  allowlists and the event log, tested on API 35–37 and phone fixtures), `:core:privilege-api`
  (`IDozeWorker` AIDL, `CommandOutcome`, `WorkerContract`, the `DeviceIdleSettings` encoder),
  `:core:privilege-worker` (the shell/root worker, the only place for hidden APIs, fixed argv
  only) and `:core:privilege` (tiers T0–T3, Shizuku, Sui and libsu root clients, `WorkerSession`
  with the 5 s bind timeout and 60 s idle unbind, capability probes and the Markdown report).
- Quality gates as CLI tasks: detekt, ktlint, licensee, forbidden calls, module graph (ADR 0010).
- Shizuku on Android 17 (ADR 0011): a fork-agnostic client; the emulator uses the
  `pm grant … API_V23` route; the report records the server's uid and version.
- Lever A redesigned (ADR 0012): `device_config device_idle` is not writable by shell on API 36–37
  and key-by-key writes drop earlier keys, so the app writes the whole global
  `device_idle_constants` string itself with WRITE_SECURE_SETTINGS (lever A now works at T1); the
  worker only reads it (`IDozeWorker` VERSION 2). The profile keys were checked against AOSP 16 and
  17 (ADR 0013). SPEC sections edited and marked.
- Shizuku-API 13.1.5 client bug found on the emulator: a bind made before the previous worker's
  death reaches the main thread joins the dying cached connection and never connects. The client
  now waits for that disconnect (at most 3 s) before binding.
- Capability probes include a lever A test write from the app process, checked in `dumpsys` and
  undone to the exact previous string.

Gate evidence (API 37 emulator, `CE2A.260420.051.A3`, `tools/emulator/p1-privilege.sh`, Shizuku
v13.7.0 thedjchi build):
- none (T0), grants (T1), shell (T2, server uid 2000) and root (T3, Shizuku after `adb root`;
  the emulator cannot give apps root): 14 of 14 instrumented tests each,
  `docs/evidence/p1/instrument-*.txt`.
- Capability reports per scenario: `docs/capabilities/sdk-gphone64-x86-64_api37_*`.
- CI green on the last code commit: https://github.com/akane599/EnforceDoze/actions/runs/42428251588

Carried over to P2:
- The engine `:core:doze` (levers A–D, hold-offs, drift, action log, `stock.json` and
  `previous.json`) and `:core:data`; second opinion on the engine command model first.
- Whether an app can observe `device_idle_constants` with a content observer, and whether
  `dumpsys settings` shows its writer (drift detection without the worker).
- Lever A persistence over 10 minutes and a reboot (probe `constants.persistence`).
- Phone session (asked for first): what One UI's `skip_sensing` does, and whether
  `protect_device_config_flags` is on there.

## P2 Engine — gate passed 2026-11-08

Gate: compressed night verdict Held with Everyday and with Classic; hold-off and drift tests pass;
Restore stock reproduces `stock.json` exactly.

Done:
- Engine model (ADR 0015, with a fresh second opinion): one actor computes a target per lever from
  profile, screen, hold-offs, tier and mode, writes only the difference with one action row and a
  read-back per write, treats drift as a read-back that differs from the last write, and guards
  each lever against write loops. Capture stock, Restore stock and Return to previous are jobs in
  the same actor.
- Modules: `:core:profile` (the six built-ins, plans, guardrails), `:core:doze` (actor, targets,
  planner, executor), `:core:doze-android` (device port over the privilege layer; hold-off sources
  for charging, calls, car mode, audio, hotspot and keep-awake apps; the host), `:core:data` (the
  engine's JSON files; Room `action`, `event` and `session` tables), `:core:evidence` (SPEC 8.4
  verdicts from the records alone).
- The app reads lever A through `dumpsys settings` and observes the global string itself
  (ADR 0014). It hosts the engine in a specialUse foreground service started at boot, after an
  update and from the app. A session recorder judges each screen-off session at screen on from the
  event log the worker reads.
- Emulators have no motion sensor, so AOSP schedules no walk before IDLE there. The P2 script steps
  the walk at the profile's timers (ADR 0016). The same source shows a constants change never
  reschedules a pending step, which closes ADR 0015's open point.
- Upstream's "wait for unlock" is ported as lever B's `untilUnlock`, off by default (ADR 0017).
- Independent engine review (`bab6b98`): releases that time out are retried; engages are saved
  before they are written; the actor survives adapter cancellations and store failures; Restore
  stock edge cases fixed.
- Lever A persistence (SPEC 4.4): the string stayed 10 minutes and survived a reboot, and the
  engine came back from BOOT_COMPLETED without logging drift. The in-app probe entry now points at
  the engine's drift check.
- Hilt (SPEC 12.2) waits for the first feature module in P5; the engine graph is hand-wired while
  the app has one service.

Gate evidence (API 37 emulator, `CE2A.260420.051.A3`, `tools/emulator/p2-engine.sh`):
- 70 of 70 checks, `docs/evidence/p2/summary.txt`:
  - Everyday and Classic nights Held, each with 2 maintenance windows
    (`night-test-*-session.txt`);
  - charging, car mode, audio and call hold-offs lift and restore on the device;
  - drift re-applied twice, the loop guard trips the third time, and clearing the guard re-applies;
  - forced idle is released once a lost worker is back;
  - persistence over 10 minutes and a reboot (`persistence-after-reboot.txt`; this run added the
    `persistence` scenario, which the default run leaves out to stay under SPEC 13's 20 minutes);
  - Restore stock reports `stockDifferences=[]`, and the string and allowlist match the start
    (`restore-stock.txt`).
- Room DAO tests on the emulator: 2 of 2, `docs/evidence/p2/journal-dao-test.txt`.
- CI green on the last code commit: https://github.com/akane599/EnforceDoze/actions/runs/42436781569

Carried over to P3:
- Event-log tag ADR (SPEC 8.1). AOSP 16 and 17 define `device_idle*` tags 34000–34010;
  DeviceIdleController writes `device_idle`, `device_idle_light`, both `_step` tags and the
  `on`/`off` start and complete tags.
- Recorder fixes:
  - use the `inactive_to` latched at the last becomeActive;
  - keep the open session across process death;
  - add a "no motion sensor" note to Did not doze (ADR 0016).
- Collectors still to build: battery and wakers (`batterystats --history`), sensor snapshots, the
  maintenance-window copy job, quick proof and export.
- The parsers' independent review comes before the P3 gate.
- Phone session, asked for first:
  - One UI's `dumpsys settings` format;
  - what `skip_sensing` does;
  - whether `protect_device_config_flags` is on;
  - the hotspot hold-off's initial state.
- A forced-idle delay is not implemented; the lever reports why (SPEC 5.3 alarm).

## P3 Evidence — gate passed 2026-11-08

Gate: compressed night produces a complete report; the app's own wakeups are 0; parser fixtures for
the API 37 emulator and the owner's phone pass (ADR 0021; the spec said API 35–37).

Done:
- Evidence sources (ADR 0018): Doze transitions from the `device_idle` and `device_idle_light`
  event-log tags, with `batterystats --history-start <cursor>` as the fallback; the history in its
  legacy (API 35) and Format 2 (API 36+) layouts. Alarm wakeups come from the `Alarm Stats:` section
  of `dumpsys alarm`, read at screen off and screen on, not from the history's `wakeupap`
  (ADR 0019).
- Recorder (ADR 0020): one worker call at screen off, a copy of the Doze lines and a sensor snapshot
  at each deep maintenance window (on `ACTION_DEVICE_IDLE_MODE_CHANGED`, no job), one timed batch at
  screen on. The open session survives the process. A gap withholds the verdict, and the timeline
  never draws what was not seen.
- Session record: verdict, battery drain (%/h and mAh), wakers per app (alarm and network wakeups,
  jobs, syncs, wakelock time), kernel wake reasons, sensor holders, and the app's own wakeups
  (unknown, never a guessed 0, when a source is missing).
- Night report (SPEC 8.5) at the first unlock after an unplugged session of 4 h (4 min in tests),
  with the last 7 nights and the stock nights as comparison. Without a secure lock the system sends
  `USER_PRESENT` before `SCREEN_ON` (seen on the emulator), so a session stored while the keyguard
  is already unlocked is reported at once. (Corrected in P4: the recorder's receiver was not
  exported and never got `USER_PRESENT`; the report came from that already-unlocked fallback.)
- Quick proof (SPEC 8.6): the levers run for real with the screen on and are undone in a
  `finally`, `dumpsys battery reset` included. A persisted mark makes the next start or worker
  change undo an interrupted proof. Worker contract version 3 adds `setBatteryUnplugged`.
- Export (SPEC 8.7): one ZIP per session or range (manifest, sessions JSON, action and event CSV,
  raw dumps, the profile files in SPEC 6.4 format) through a non-exported `FileProvider`.
- Independent parser review (`0b95993`):
  - history lines before a `TIME:` line take their year from the read;
  - the repeated daylight-saving hour keeps time moving forward;
  - impossible dates and oversized numbers are unparsed instead of thrown;
  - unknown Doze state codes withhold the verdict;
  - unread alarm lines leave the app's own wakeups unknown.

- ADR 0021 (owner's decision): device tests run on API 37 only, on the project's own AVD
  `ed-api37` and the phone; `minSdk` stays 34 without tests below 37; the `pixel-api*` AVDs are
  left to the other projects.
- The gate runs found and fixed:
  - without a secure lock, `USER_PRESENT` comes before `SCREEN_ON`, so no night was reported;
  - the engine's screen-off writes, logged 114 ms before the recorder's start, were missing from
    the report and the session export;
  - two contract tests assumed the battery was not held and that `NEXT:` is the last line.

Gate evidence (API 37 emulator, own AVD `ed-api37`, `CE2A.260420.051.A3`,
`tools/emulator/p3-evidence.sh`, about 11 minutes):
- 60 checks pass, 0 fail (`docs/evidence/p3/summary.txt`).
- Test Everyday (4 min) and Test Classic (5 min) nights: both Held, the app's own wakeups 0, alarm
  stats read at both ends, the screen-on collection took 105 ms and 80 ms, sensor snapshots at screen
  off, each maintenance window and screen on, no gap in the Doze record.
- Each night report: the verdict line, a timeline with deep idle and maintenance windows, the
  comparison with earlier nights and with stock, the wakers without the app itself; the Classic
  report lists the screen-off writes and their release at screen on.
- Quick proof: eight steps ok, deep idle confirmed, every lever and the battery given back.
- Export: the all-sessions ZIP (manifest, sessions, action and event CSV, profile files, raw dumps)
  and a one-session ZIP.
- Restore stock: no key differs from `stock.json`, the global string, forced idle, sensors and the
  allowlist as before the run.
- Worker contract 17/17 as Shizuku; Room DAO 3/3.
- Rerun after the P4 receiver fix (the recorder now gets `USER_PRESENT`): 60/60 again; the
  evidence above is from that rerun.
- The same gate had passed once on `pixel-api37` (same image) before ADR 0021; that run's evidence
  was replaced by this one.
- Parser fixtures: every parser runs on the API 37 emulator capture and the One UI 9 phone
  capture, and `alarm.txt` was added to the API 37 emulator capture. The API 35 and 36 captures
  still pass as extra cases (ADR 0021).
- CI green on the last code commit (`2cff021`):
  https://github.com/akane599/EnforceDoze/actions/runs/42452906340

Carried over to P4:
- The battery history rewrites a record changed within 1 s of the previous one at its old time
  (`BatteryStatsHistory`, 17 lines 1679–1729). So a change merged into the record at the
  screen-off cursor can fall before it and be missed by the screen-on read. The impact is small;
  revisit if a phone night shows it.
- A history read cut off before `NEXT:` is still used for coverage; the pipe makes this unlikely.
- Phone session items from P2 still stand (One UI `dumpsys settings`, `skip_sensing`,
  `protect_device_config_flags`, hotspot initial state).
- The forced-idle delay alarm (SPEC 5.3) is still not implemented; the lever reports why.

## P4 Profiles and Recommended — gate passed 2026-11-08

Gate: all policy fixtures pass; day-to-night and night-to-day switches tested; profile import and
export round-trip.

Done:
- Custom profiles (SPEC 6.4, ADR 0025): import collects every problem instead of stopping at the
  first; an import never replaces a profile; one file per profile, written atomically; One UI keys
  are kept with "effect unknown on this phone"; clone.
- Plans and switching (SPEC 6.5, ADR 0024): the engine owns the schedule as pure steps. Night begins
  at the first awake moment inside the window (the window-start alarm with the screen on, else a
  maintenance window or a screen change); day returns at the first unlock after the window end. The
  host sets one `RTC` `setWindow` listener alarm, never while the screen is off. `APPLY_PROFILE`
  overrides the plan until `APPLY_PLAN`. Every switch is a log row with its reason.
- The recommendation policy (SPEC 7, ADR 0026, second opinion recorded): `:core:recommend`, pure,
  `recommend(history, answers)`. Signals S, D, M, N and R, each measured with its count or unknown
  with a reason; sessions carry their provenance (Stock, Tuned, Unknown), so D and R count stock
  time only. Rules 1–5, the learned night window (DST-safe), confidence, the feedback loop and the
  card checks. 13 fixture histories read as real owners: thin, commuter, desk worker, night
  charger, sleeper, the Right-away and It-can-wait variants, already dozing, the owner's own phone
  that never ran stock, two-day histories and a week across the spring clock change. Low battery
  (the Strict card) has its own test.
- Fixes found on the way:
  - `USER_PRESENT` comes from SystemUI, not the system uid, so an unexported receiver never gets it
    (`BroadcastSkipPolicy`, `android-17.0.0_r1`). The engine host and the recorder now export those
    receivers; their filters hold only protected broadcasts. This also corrects the P3 note above.
  - A command answered before its status was published, so the debug reply could be stale.
  - Cancelling an alarm that was not set made AlarmManager log a warning.
- Independent reviews:
  - Recommender (ADR 0026 "Review"): a step that undid itself once applied, a step stricter than the
    fresh plan, Pocket hiding its own signal, D and R ageing out, sessions across the history's edges,
    nights begun before it, floating-point boundaries, stale reasons. All fixed with tests.
  - Plan engine (ADR 0025): a screen on without the keyguard now ends the night; an unlock with the
    screen off only books the day; a missing profile is logged once and a missing override ends; the
    night alarm is cancelled at screen off; a plan that does not convert no longer takes the book
    with it.

Gate evidence:
- JVM: `:core:recommend` 50 tests (13 fixture histories, every threshold on both sides), plan
  switching in `PlanSwitchTest`, profile round trips in `ProfileFilesTest` (every built-in and a
  custom profile survive export and import unchanged; the SPEC 6.4 example imports as Pocket).
- Emulator (`ed-api37`, `CE2A.260420.051.A3`, `tools/emulator/p4-plan.sh`, Swipe lock turned on and
  put back), about 8 minutes: 42 checks pass, 0 fail (`docs/evidence/p4/summary.txt`).
  - Alarm: one non-wakeup `RTC` alarm at the window start with a 10-minute window; the night came
    10 s after the start with the screen on, logged as SCHEDULE, and the next night's alarm was set.
  - Unlock: the lock screen past the end keeps Night; the first unlock after the end brings Everyday.
    `USER_PRESENT` reaches the engine (`unlock-broadcasts.txt`).
  - Maintenance: in deep idle past the window start the day stays; the maintenance window starts
    Night with the screen off and the sensors restricted; no alarm is set while the screen is off.
  - Restore: a plan without a night cancels the alarm; the global string, forced idle and sensors as
    before the run; the AVD's lock and timeout settings put back.
- CI green on `7db800d`, which holds the last code commit: https://github.com/akane599/EnforceDoze/actions/runs/42465227652

Carried over to P5:
- The recommender's adapters: day-zero sources and `SessionRow` to `ScreenOffSession`, with one
  shared stock test against `SessionRecorder`, when the Recommended screen is wired.
- Deleting the profile in use, or re-tapping the active profile, needs a UI rule: the engine ends a
  missing override only at the next start, and a tap on the active profile becomes an override.
- P3 carry-overs still stand.

## P5 UI and design — gate passed 2026-11-16

- Committed: Home, the night report and Profiles with their screenshot sets (ADR 0028–0030).
- Committed on 2026-11-16: Plan and Recommended, Log, Settings, Allowlist, Sensors and Onboarding with
  their screenshot sets; the quick-proof card on Home; `shoot` collects garbage before each capture
  (flat frames, ADR 0030).
- `:app` wiring (2026-11-16): a Compose launcher activity, Navigation 3, the nine screen sources
  over shared engine, evidence and privilege services, and the report mapper with its JVM tests.
- Day zero (2026-11-16): the first recommendation comes from the phone's battery history and UsageStats
  screen events (`DayZero`); the durable grants are given through the worker once Shizuku allows it.
  Untested on a device yet: the emulator run after 09:00 covers it.
  Still open in P5, each a spec item, not optional:
  - the flag sync worker calls (contract VERSION 4) still need their emulator contract test run;
  - an app waker's wakeup count includes alarm wakeups only when both alarm dumps were read
    (ADR 0019); the report's own-wakeups figure already says "unknown" then, the per-app rows do not;
  - the upstream Java screens and services are still in the APK, but since ADR 0036 none of them is
    registered;
  - the automation API came in P6 (ADR 0033).
- Design pass (2026-11-16):
  - `DESIGN.md` records the shipped tokens, and `PaletteTest` checks its colour table against the theme;
  - critique and audit by a fresh reviewer found no P0 and five P1s, all fixed (ADR 0030), plus most
    P2s and P3s;
  - `impeccable detect` reads web files only: it reports zero on this Compose app without testing it;
  - a cold-start macrobenchmark (`:testing:benchmark`) and `tools/emulator/p5-ui.sh`, which runs it
    and a smoke run under Shizuku (grants, tiles, the sensors confirmation) on the API 37 emulator;
  - the review package (`EnforceDoze-p5-review-20261116`, ZIP and one-page PDF) is in the owner's
    projects folder;
  - still open from the audit (P2): two panes on a tablet exist only for Log/Report and Profiles. The
    shared table columns moved to `:core:design` (`Sizes.valueColumn`, `timeColumn`, `markColumn`);
  - Log rows now carry their session's or night's strip, from one query of transitions (ADR 0028);
- Joined nights (ADR 0031, owner's rule of 2026-11-08):
  - one rule in `Nights`, used by the recorder, Signals and the feedback loop;
  - night rows with their own figures;
  - the report's wake-up marks.
- Nights at any hour (ADR 0032, owner's answers of 2026-11-16):
  - no clock window;
  - the longest rest within 12 h of another is the night, and it takes the place of a shorter
    night's report;
  - no fixed Night window when the starts spread over more than 3 h. Night is offered by hand
    instead.
- The emulator gate scripts pin adb to the emulator, since the owner's S22 can be connected over adb.
- Emulator run, 2026-11-16 (`tools/emulator/p5-ui.sh`, API 37), passed with nothing failing:
  - the release build's cold start has a median `timeToInitialDisplayMs` of about 200 ms over 10 runs,
    against a limit of 500 ms;
  - DUMP, WRITE_SECURE_SETTINGS and usage access arrive through the worker on the first run;
  - both tiles are in Quick Settings, and the sensors tile asks before it acts;
  - nothing crashed.
- That run found a real bug. The privilege controller followed Shizuku only while the engine ran, so
  on the first run the tier stayed T0 and the grants never came. `PrivilegeController.watch()` now
  follows Shizuku for the whole process.
- The smoke run also needed the order of ADR 0011: start the Shizuku server after the app.
- The emulator scripts no longer reuse an emulator that is already running, even `ed-api37`. Another
  session or the owner may be using it.
- For the `:app` mapper:
  - the reason line of a Partly night with no break and no late arrival;
  - `ReportSummary.sessionId` is the night's first session, and the route finds the night by it
    (`nightAround`).
- Phone session, 2026-11-16, read-only, on the Galaxy S22 (SM-S901E, One UI 8, Android 16 / API 36,
  `BP2A.250605.031.A3`). The S25 Ultra is in service, and the owner offered the S22. These results
  are One UI evidence at best-effort level (ADR 0022); recheck the starred ones on the S25 (One UI 9).
  Nothing was installed or written, and the S22's existing adb link was left as it was.
  - `dumpsys settings`*:
    - same tables and row grammar as AOSP; all 3 129 rows match the parser's row pattern;
    - One UI ends every row with ` isValuePreservedInRestore:<bool>`, and 2 113 rows have no
      `default:` before it;
    - the parser now strips it. Otherwise lever A's read-back would have seen a changed value and
      corrected it forever. The API 37 emulator prints none.
  - `skip_sensing`*:
    - listed in `dumpsys deviceidle` with `skip_sensing=false` and `skip_locating=true`;
    - no global constants string is set on this phone;
    - the event-log buffer held only ACTIVE and INACTIVE, so what the key does cannot be seen
      without a write. It stays "effect unknown" (SPEC 6.2).
  - `protect_device_config_flags`: on.
    - Shell holds `WRITE_ALLOWLISTED_DEVICE_CONFIG` and not `WRITE_DEVICE_CONFIG`, as on the
      emulators. `aflags` needs root there.
    - ADR 0012's global-string path stands.
  - Hotspot initial state:
    - `WIFI_AP_STATE_CHANGED` is in neither sticky list, and `cmd wifi status` shows no soft-AP
      state;
    - the hold-off still starts as off until the first broadcast (unchanged).

## P6 Integrations — gate passed 2026-11-16

- Automation API (SPEC 11.1, ADR 0033, 0034): a token per client instead of a permission, kept as a
  SHA-256; the receiver is disabled while the switch is off; one state change per 30 s across all
  clients; every call is an `AUTOMATION` journal event. A fresh security review found no way in without
  a token; its three points are fixed. `docs/automation.md` is the public contract.
- Switch-over (SPEC 11.4): `previous.json` against `stock.json` shows what the old setup set; the import
  makes a custom profile through the usual guardrails; the check passes after one screen off and on with
  no foreign write while EnforceDoze holds the string; the way back is "Return to my previous setup".
  Upstream EnforceDoze, ForceDoze and Battery Guru are found by app id ("Two Doze managers").
- Evidence provider for Coulomb (SPEC 11.3, ADR 0035): `status` and `sessions`, signature permission
  plus a caller check, an `OPEN_REPORT` alias for the report link. A fresh second opinion shaped the
  contract and found two `GET_STATUS` bugs (raw session instead of the night; a made-up deep share of
  0), fixed through one shared last-result function.
- Log rows show their session's strip.
- Security, 2026-11-16 (ADR 0036): upstream's receivers were still registered and exported without a
  permission. `ADD_WHITELIST` pasted its extra into a shell command run as this app, which holds the
  durable grants. All 24 upstream components left the manifest, and `ManifestSafetyTest` guards what
  stays exported. Parity row 8 (allowlist calls) is dropped after a second opinion (Q13).
- The evidence provider's security review found that `OPEN_REPORT` could be sent to `MainActivity`
  directly, skipping the alias's permission. Fixed: the route is taken only through the alias.
- Gate: the JVM tests pass (automation, switch-over, provider contract), and so does the emulator run
  (`tools/emulator/p6-integrations.sh`, API 37, 2026-11-16): 30 checks, none failed. Evidence is in
  `docs/evidence/p6`.
  - The provider:
    - the stand-in for Coulomb gets the signature permission in both install orders;
    - it reads status and sessions with a limit, and refusals hold;
    - the shell is denied both the provider and the report alias.
  - No upstream receiver answers.
  - The automation API:
    - with the API off, nothing reaches the app;
    - a bad token is rejected and logged;
    - a token applies Everyday;
    - a second change within 30 s is dropped;
    - `SENSORS_OFF` without `on` is rejected;
    - `GET_STATUS` replies;
    - turning the API off disables the receiver.
  - The switch-over, against Tasker values written from the shell:
    - the found setup and its import;
    - a foreign write at screen off fails the check;
    - a clean screen off and on completes it;
    - "Return to my previous setup" puts the Tasker string back and leaves EnforceDoze hands off.
- Upstream code (ADR 0037, after a second opinion): the fourteen leaf classes whose rows are covered are
  removed.
- Open spec work, found by the same review, to finish before P7's gate:
  - rows 11–14, the root-tier extras. They get a safety ADR first: Wi-Fi off cuts Wi-Fi calling, and
    a suspended clock app misses alarms;
  - row 35, the battery-optimisation and "Never sleeping apps" step (SPEC 3.3).
- Row 35 (be0b6ad): the onboarding's keep-alive step, with Samsung's "Never sleeping apps" path.
- Rows 22, 25 and 32 (9cff504): keep-awake, the notifications and the tiles have tests of their own.
- Rows 11–14, the root-tier extras (ADR 0038, after a second opinion):
  - biometrics are dropped; the key does nothing on API 37 with the platform flag on;
  - Wi-Fi off, mobile data off and app suspension are engine levers at T3 (1da9137 worker, dcbd23a engine);
  - they come on only at screen off with no hold-off, on a fresh read, and go off at every screen on;
  - `ExtrasEngineTest` (15 cases), `NeverSuspendRulesTest`, worker and device tests, `settings-extras` goldens;
  - the emulator run at T3 is `tools/emulator/p6-extras.sh` (76d7363).
- The engine review of the extras (ADR 0038 addendum) found six issues. All six are fixed, each with
  a test (49b091a). The first emulator run also showed that `activeNetwork` is null for an app without
  `INTERNET`, so the reader now uses the list of networks. The T3 run on `ed-api37` then passed 36 of
  36 checks (`docs/evidence/p6-extras`).
- ADR 0037 is complete (see its outcome). The app is Kotlin only: the platform theme, no upstream
  libraries, only English and Turkish, and the fork's own package. `tools/ci/permissions.sh` pins the
  14 merged permissions.
- The build server: the shared Gradle volume filled up on 2026-11-16, and the build failed with "No
  space left on device". Freed about 2.3 GB:
  - Gradle 8.13, 8.14.2 and 9.7.1 caches and wrappers, which no project on the machine uses;
  - build-cache entries past Gradle's own 7-day retention.

  Free space was still only 1.4 GB.

## P7 Hardening and release — in progress

Gate: the SPEC 15 checklist is green with evidence (`docs/acceptance.md`); the full emulator suite runs
in under 20 minutes; the docs are written; a signed 1.0.0 is ready for the owner to publish.

- The emulator suite (ADR 0039):
  - `tools/emulator/suite.sh` boots `ed-api37` once and runs every phase's script against it;
  - every script now follows the owner's akane-linux rules through `tools/emulator/lib.sh`: check the
    load, never reuse a running emulator, shut down only its own;
  - first run (2026-11-16): 1090 s in all, every phase green except P3's compressed night.
- That P3 failure was real. The night counted one wakeup of the app's own: the system's held-back post
  of the engine's foreground-service notification, 10 s after the engine started. It landed in deep
  idle because the suite goes from setup to screen off at once. The notification now shows immediately
  (`FOREGROUND_SERVICE_IMMEDIATE`). The same thing could happen after a reboot.
- Checklist gaps closed with tests:
  - `ContrastTest`, which found two misses in the light theme:
    - Material's `errorContainer` was 4.4:1 for critical text. It is now `raised`.
    - The onboarding's current-step mark was yellow on white, 1.3:1. It now has an ink ring.
  - `StripWithoutColourTest`: the strip in lightness alone;
  - `HomeStripSummaryTest` and `ReportStripSummaryTest`: the TalkBack summary;
  - `FollowRecommendationTest`: no plan switch without a tap while following is off.
- Docs: `README.md`, `docs/parity.md`, `CHANGELOG.md`, `docs/release.md` and `docs/acceptance.md`.
  Upstream's repository files are removed (parity row 41).
- Release: `tools/release/build-release.sh` builds the release unsigned and signs it with `apksigner`,
  reading the password from its file. It checks the signer digest. The version is 1.0.0 (code 10000).
  - Release builds no longer inherit debug signing from `defaultConfig`.
  - The APK is built and verified, but not published: publishing is the owner's.
- No backup or device transfer of the app's files (ADR 0039). Lint's backup and obsolete-folder
  warnings are gone with it.
- Put off by the owner (2026-11-26): the green rerun of the suite.
  - A rerun started that day on a new `ed-api37`: P1 and P2 passed, and the owner called it off during
    P3's night. Its partial evidence is not kept, and the P3 fix is still unchecked on the emulator.
  - `ed-api37` is deleted. A later run uses an API 37 AVD that exists on akane-linux (ADR 0039, Q16).
- The signed 1.0.0 APK went to the owner's phone by Taildrop on 2026-11-26. It is not published.
