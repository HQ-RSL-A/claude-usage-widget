# log.md - claude-usage-widget

Newest entry on top.

## 2026-12-15 18:55 PT

v0.6.1 (Rahul: "option one", release it). The Grok Bot reader no longer checks `schemaVersion` in either file; the fields decide, and fields that moved or changed type still say "Grok Bot changed how it saves usage". Tests: any version (1, 4, null, none) is read, a slot of another version is read, a v4 with moved fields says changed. 402 pass. Version 0.6.1, build 10.

Real-Mac pass: Release archive with CI's flags installed over v0.6.0 (old app moved to the Trash, a copy in the session scratchpad). No SecurityAgent in 25 s, 0.0% CPU, `THIRD-PARTY-NOTICES.md` in Resources. Tooltip: "Claude Weekly: 91% left" and "Grok Bot Weekly: 99% left, resets Tue 1:21 PM", matching the file Grok Bot wrote at 6:45 PM after its weekly reset (0.67% used). The popover's Accessibility dump came back empty twice; not retried, the tooltip reads the same states.

Released: tag v0.6.1 on d06b48f, CI green (tests and DMG), CI's DMG installed on Rahul's Mac (0.6.1, no prompt, 0.0% CPU, Grok Bot 99% left). v0.6.0's release, DMG and tag deleted (its commit: 941ef2fed1fa202a9cb5650a7b21c7ab0a6d26ca). HQ-639 Done.

## 2026-12-15 18:44 PT

Grok Bot stopped showing in the panel. Cause: Grok Bot 1.11.3 now saves its weekly usage file as `schemaVersion: 3`, and the reader only accepted 2, so the panel said "Grok Bot changed how it saves usage". The fields it reads did not move. Fix: accept 2 and 3 (`GrokBotReader.usageSchemaVersions`), test `testSchemaThreeIsRead` from the real shape, unknown-version test moved to 4. 401 tests pass; a one-off harness running the real reader on Rahul's real file read 31% used. Not released yet: the installed app is still v0.6.0.

## 2026-11-04 17:17 PT

Session wrap. Rahul said "I need to download the latest version locally", so his Mac now runs the released v0.6.0 DMG in `/Applications`. Checked after install:
- version 0.6.0, ad-hoc linker signature (CI's build)
- no password dialog in 20 s
- 0.0% CPU
- the menu bar shows the Claude mark and "77% remain"

The local build it replaced was copied to the session scratchpad and will vanish with it. At his word, UseReserve was removed. Its app and its `~/Library/Preferences/app.usereserve.plist` were moved to the Trash, not emptied. The widget is now his only usage meter.

**State:** GitHub has `main`, the tag `v0.6.0` and its release, and nothing else. The local repo has only `main`, in step with `origin/main` apart from this entry. HQ-188 (battery and password) and HQ-189 (UseReserve-style panel) are closed.

**Next steps for whoever picks this up cold:**
- Open follow-ups are on Linear. HQ-142 holds the deferred review notes, now including v0.6.0's can-wait list. HQ-143 is removing the embedded login. HQ-118 is the 80% notification.
- Replacing the app may have reset Open at Login. If the widget is missing after a restart, Rahul turns it back on in the "..." menu.
- Never driven live:
  - waking from sleep
  - the real "..." menu show/hide
  - a light menu bar
  - macOS 13
  - Codex against ChatGPT (not installed, OpenAI cancelled 2026-10-30)

  When Codex gets signed in again, check its section first: the endpoint and headers come from CodexBar.
- The decisions made on Rahul's behalf are in `docs/plans/2026-11-04-v0.6.0-rulings.md`.

## 2026-11-04 17:05 PT

v0.6.0 is released: https://github.com/HQ-RSL-A/claude-usage-widget/releases/tag/v0.6.0. Rahul picked "1": merge and release.
- **Git:** merge `941ef2f` on `main` (its tree is identical to the tested branch's), annotated tag `v0.6.0`.
- **CI:** both runs green on GitHub's macOS 15 / Xcode 16 runner. The Tests run passed, which is the first time this suite has run on Xcode 16. The DMG build passed.
- **DMG:** 882,067 bytes. Downloaded and checked: 0.6.0 (9), `AppIcon.icns`, `Assets.car`, `THIRD-PARTY-NOTICES.md` inside, ad-hoc linker signature.

Then, per the rule in `CLAUDE.md`, the v0.5.0 release, its DMG and its tag were deleted. v0.5.0 pointed at `6f8a8b657350`. v0.5.1 was never released on its own; its fixes ship in v0.6.0. GitHub has one branch (`main`), one tag and one release.

All 13 merged work branches are deleted locally, and none were ever pushed. Their worktrees went earlier. HQ-188 and HQ-189 are closed.

Rahul's Mac runs the local Release build of the final commit (`c79a02e`). The later commits are docs only, so the released code is the same.

## 2026-11-04 16:50 PT

v0.6.0 is final on `feat/usage-panel` (head after this entry), and it's installed in `/Applications`. It is not merged to `main`, not pushed and not tagged, which is Rahul's call. The whole branch had a final review in three parallel areas (data and security, menu bar and battery, panel and docs) plus the Task 9 gate.

**Fixed in one wave** (three fixers, one per area, each re-checked):
- A new sign-in no longer shows the previous session's Claude numbers.
- The panel replaces only the sections that changed, instead of rebuilding everything every minute.
- The MIT notice ships inside the app (`Contents/Resources/THIRD-PARTY-NOTICES.md`) and the release notes link it.
- Wake re-renders at once, so pre-sleep numbers dim before they're refreshed.
- A hidden Claude stops its usage polling.
- A signed-out Claude shows "Sign in" when nothing shown is current. Other services without numbers show "No data".
- A limit whose reset passed makes a reading old only if the reading was taken before that reset.
- `HTTP.session` has no URL cache at all.
- A half-written Codex `auth.json` keeps the last numbers.
- A refresh asked for mid-pass runs one more pass.
- The amber badge is darker on a light menu bar.
- Grok Bot's copy is "No included usage on this plan".
- Dead code and tests that couldn't fail were removed.

**Tests:** 399.

**Real Mac check:**
- No `SecurityAgent` dialog.
- 0.0% CPU.
- The bar shows the Claude mark and "77% remain", matching UseReserve beside it.
- The panel shows Claude Weekly 77% (Nov 10) and Grok Bot Weekly 93% (Nov 10). No Codex section.
- Hiding and showing Grok Bot through preferences removed its section and brought it back. With Claude hidden, nothing went to the network when the panel opened.

**Not verified live:** wake from sleep, the real "..." menu toggles, a light menu bar, macOS 13, CI's Xcode 16 build, Codex against ChatGPT.

**Decisions made on Rahul's behalf:** `docs/plans/2026-11-04-v0.6.0-rulings.md`.

## 2026-11-04 15:30 PT

v0.6.0 on branch `feat/usage-panel`, not merged, not pushed, not tagged; the Release build (CI's flags) is installed in `/Applications` on Rahul's Mac, and the v0.5.1 app it replaced is kept only in the session scratchpad. HQ-189. Rahul uses UseReserve beside the widget and wanted "a logo and 90% remain" in the menu bar, "all the other LLMs' usages with their icons" in the panel and a better app icon: Claude, Grok Bot and Codex, not Antigravity. Spec `docs/plans/2026-11-04-v0.6.0-usage-panel-design.md`, plan `docs/plans/2026-11-04-v0.6.0-implementation-plan.md`.

Built: the menu bar item is the logo of the service with the lowest limit and "N% remain" in the system's own text, a fixed width, a badge dot on the logo as the only color; the panel is "Usage Remaining" with a "..." menu (Refresh, Menu Bar Shows, Show, Open at Login, Sign Out of Claude, Quit) and one section per service with the Mac app's own icon; Grok Bot is read from the files its Mac app saves and Codex from its `auth.json` and ChatGPT's usage endpoint, both by `ServicesPoller` every five minutes, on wake and when the panel opens after a minute; a hidden service is not read; new "reserve tank" app icon. This last task wired it together (`AppDelegate`), deleted `MenuBarLayout` (the old `menuBarShows` key goes at launch with `ringMetricMode`), made the menu bar and the panel share one rule for "current" (`ServiceState.isCurrent`), changed "72 hr ago" to "3 days ago", emptied the old URL cache at launch (it held bearer tokens, Claude Code's among them, from `URLSession.shared`), gave the panel a darker amber and red on a light appearance, cached the panel icons, stopped dimming "Sign in" and named the item "Usage Remaining" for VoiceOver. `THIRD-PARTY-NOTICES.md` carries Lobe Icons' MIT text for the Claude and Codex marks.

Checked on the real Mac (archive with CI's flags, `AXPress` through System Events, nothing clicked by position): no `SecurityAgent` process in 25 one-second polls after each of three launches; `top` 0.0 to 0.8% CPU (the 0.8 is in the first ten seconds after launch), 0.0 after; the menu bar shows the Claude mark and "81% remain"; the popover shows Claude (Weekly 81%, Nov 10) and Grok Bot (Weekly 93%, Nov 10, "Updated 2 hr ago") and no Codex section; preview `critical`, `stale` and `signedOut` through the real wiring looked right (red and amber numbers, dimmed stale rows with "Updated 1 day ago", Claude's buttons inside its section). The old `Cache.db` went from 40 rows to 0 and holds no token text. The real pass found a bug the fixtures could not: the account-slot blob holds `google-oauth2|<id>` but Grok Bot names the usage file after the escaped slot (`%7C`), so the first build said "Open Grok Bot to load its usage" next to a reading that was there. v0.5.1 was put back from the backup, `GrokBotReader` now escapes the slot (a slot saved already escaped is still found), and the pass was run again on the fixed build. The plan's rule that a limit whose reset has passed makes the whole reading not current did not misfire: with fresh numbers Claude was never dimmed, and the live Claude reading has only the weekly bucket (an idle session is absent, not a past reset), so the rule stays as planned. 380 tests (353 before this task); 23 mutations of the new code, each killed by the test meant to catch it.

Not verified: Codex against live ChatGPT (not installed, OpenAI cancelled; the endpoint, headers and shape are from CodexBar), a light menu bar or macOS 13, Open at Login after replacing the app bundle, hiding a service through the real "..." menu (it opens a menu that blocks while open, so it was left to the unit tests), Claude hidden still being polled. Orphans left on purpose: `UsageText.detail` and `UsageText.percentLeft(_:)` have no caller in the app now.

Next steps for whoever picks this up cold: merging, tagging and releasing v0.6.0 is Rahul's call; when it ships, delete the previous release, its DMG and its tag, as the rule in `CLAUDE.md` says. Every update changes the ad-hoc signature but Claude Code's sign-in is read through `/usr/bin/security`, so no password prompt is expected. If a Claude reading ever keeps a past `resets_at` and dims for no reason, narrow `ServiceState.isCurrent` to limits whose reset is after the reading.

## 2026-11-04 12:23 PT

v0.5.1 on branch `fix/battery-keychain`, not merged, not pushed, not tagged; installed in `/Applications` on Rahul's Mac. Rahul: the widget "drains battery a lot and gets flagged by Mac's battery app almost always", and "Everytime I quit the app, it requires me log in again by entering my Mac password".

Battery: a 3 s `sample` of v0.5.0 showed an endless redraw loop. macOS redraws the status item's copy on each display and sets the button's appearance before every redraw (`_redrawReplicantSnapshot` -> `setAppearance:`); the `effectiveAppearance` KVO observer answered by setting a new image, which queued the next redraw. Measured on v0.5.0: widget 79 to 87% CPU, WindowServer 38 to 47%, MenuBarAgent 12%. Fix: no appearance observer; the image picks white or black while it is drawn (`NSAppearance.currentDrawing()`, `cacheMode = .never`), so each display gets its own color from one image; `StatusItemRenderer` sets image, tooltip and VoiceOver value only when each changed. Measured on v0.5.1: widget 0.0% CPU, 1 idle wakeup per sample, WindowServer 17%, MenuBarAgent no longer in the top list; a 3 s sample shows the main thread idle in the run loop, no `_updateReplicants`.

Password prompt: Claude Code's Keychain item trusts only `/usr/bin/security` (it writes the item with that tool), and every Claude Code token refresh rewrites the item and resets its partition list to `apple-tool:`, so "Always Allow" never stuck for the widget (the item had been rewritten at 11:32 that morning; two stale widget cdhashes sat in its access list). Fix: the widget reads the item through `/usr/bin/security find-generic-password -w` (`SecurityToolClaudeCodeCredentials`, `ProcessRunner`, 10 s timeout, exit 44 = not found, other failures count as denied). `read()` is async now. Verified: two launches of the installed v0.5.1 with Claude Code's sign-in, no SecurityAgent process for 15 to 20 s after either, tooltip showing real numbers ("Weekly (all models): 89% left").

Checked on the real menu bar: the icon looks as before; preview `amber` (real widget quit for it, then reopened) drew white digits and an amber arc on both displays' menu bars (Odyssey and built-in), 0.0% CPU. 214 tests (15 new: one image drawn in dark then light, cache mode, renderer applies only changes, reader exit codes and timeout with a fake runner, a real `/usr/bin/security` round trip under `io.rsla.ClaudeUsageWidget.tests.claudecode`, the runner's timeout and launch failure); the appearance test and the renderer tests fail against the old behavior (mutation check). Not verified: a light menu bar on the real Mac (both of Rahul's were dark; pixel-tested both ways); whether Open at Login survived replacing the app bundle (not checked: `sfltool dumpbtm` asks for admin).

## 2026-10-27 00:58 PT

Session wrap. State: `main` is at v0.5.0 (`c7f0a6b`), GitHub has one branch, one tag and one release. Rahul's Mac runs v0.5.0 from `/Applications` (the local Release build of the tagged commit) with Open at Login on. Since the entry below: HQ-116 (Apple Developer Program) closed at Rahul's word, not worth $99 a year while he is the main user, which leaves nothing on his list for this app.

Next steps for whoever picks this up cold:
- Open follow-ups are Linear issues: HQ-142 (deferred review notes, now including v0.5.0's five minors and what was never verified), HQ-143 (v0.6.0, remove the embedded login), HQ-118 (80% notification).
- The first time the widget sees an idle session (no messages for 5+ hours), record whether the endpoint sends `utilization: 0` or null; the spec says why it matters (a dash instead of 100).
- Every update changes the ad-hoc signature, so the first launch after one asks once to read Claude Code's sign-in.
- Check UI on the real menu bar with preview mode (`brain.md` Testing): quit his installed copy first, reopen it after, and never click by screen position while he is using the Mac.
- When a release ships, delete the previous one (rule in `CLAUDE.md`).

## 2026-10-27 00:32 PT

v0.5.0 released: https://github.com/HQ-RSL-A/claude-usage-widget/releases/tag/v0.5.0 (merge `6f8a8b6`, tag `v0.5.0`; CI tests and the DMG build green; DMG 472,599 bytes). Rahul said "merge to main and deploy and make sure my mac app is up to date". Before the tag: the Release build from `main` (CI's signing flags) replaced v0.4.2 in `/Applications`, Rahul allowed the Keychain prompt for Claude Code's sign-in, and the menu bar showed his real numbers (67 and 20 left, tooltip with both reset times); he ticked Open at Login on it (no beep, no Settings pane, so macOS accepted it). The released DMG was downloaded, checked (0.5.0, icon present, ad-hoc linker signature) and opened in preview mode beside the installed app, then closed. His installed copy is the local build of the tagged commit, kept to avoid a second Keychain prompt. HQ-114 and HQ-119 closed; HQ-143 renamed to v0.6.0; the review's deferred minors are a comment on HQ-142. Then, at Rahul's word ("Delete it, and always do this"), the v0.4.2 release, its DMG and its tag were deleted (v0.4.2 pointed at `b21133b11e9d`); GitHub has one branch, one tag and one release again, and deleting the previous release is now a standing rule in `CLAUDE.md`.

Lesson: `sfltool dumpbtm` now asks for admin (Touch ID) on every run. A 5-second polling loop put that dialog on Rahul's screen repeatedly; the shared memory note was corrected.

## 2026-10-27 00:00 PT

v0.5.0 on branch `feat/menu-bar-numbers`, not merged, not tagged. Rahul's ask: show what's left of the session and the week in the menu bar without opening the popover ("it can rotate between those two numbers, or something better"), plus other UI fixes. He chose numbers that count down (what's left) with bars and rings that still fill with use, and mid-build asked for white digits because colored ones get lost on colored wallpapers.

Built: two rings side by side (session, week), the number left inside each, digits in the menu bar's color, only arcs amber or red; dimmed dashes when signed out or without numbers, dimmed numbers after 15 minutes without a refresh; tooltip with both limits and reset times (HQ-119); VoiceOver label and value. Popover: "88% left" rows, "Resets in 3 hr 10 min" (weekly too when under a day), "Limit reached", a status line that stays current ("Updated in 0 seconds" was stuck), refresh spinner, and a gear menu (Show in Menu Bar: Session and Week, Session Only, Week Only; Open at Login, HQ-114) replacing the Session/Weekly switch. Extra fetch 10 s after a reset and on wake; one fetch at a time. Preview mode (`-previewUsage <scenario>`) for checking the real menu bar without the Keychain. 196 tests. Design: `docs/plans/2026-10-26-v0.5.0-menu-bar-numbers-design.md`. Plan: `docs/plans/2026-10-26-v0.5.0-implementation-plan.md`.

Checked on the real menu bar with a Release build made with CI's signing flags: every preview scenario screenshotted, tooltip and VoiceOver label read through System Events, popover screenshotted. Rahul used the gear menu himself while the build ran (layout changed to Week Only, then Session Only), saw white digits after his readability note, and chose to keep the amber and red arcs. Dropped from the playback: Cmd-R (a popover from a menu bar app that never activates gets no key presses). Lesson: clicking by screen position while Rahul uses the Mac landed once on his Chrome toolbar; drive the app through Accessibility, or ask him.

Final whole-branch review (fresh reviewer): no Critical. Fixed with tests first: the refresh spinner kept spinning after a session expiry or a sign-out mid-fetch; "100" touched the ring (now 6.8 pt, slightly tighter); a huge utilization would crash the whole-number conversion (clamped first); release notes in `build.yml` described the old ring. 199 tests. Deferred minors: the wake fetch can race the network (numbers stay old until the next poll); refresh while unreachable has no spinner or guard (older behavior); a failing first fetch leaves the tooltip saying "updating"; half-point utilizations (14.5, 28.5, 56.5, 57.5) round one point off; preview mode also reads a persisted `previewUsage` default. Unverified: digit color on a light menu bar (follows `effectiveAppearance`, pixel-tested both ways, seen only on a dark one).

Before the tag: done, see the entry above.

## 2026-10-12 20:45 PT

Session wrap. State: `main` is at v0.4.2 and GitHub has one branch, one tag and one release. Since the entry below: Rahul asked for the widget's saved data to be wiped from his Mac too, so its Keychain item `io.rsla.ClaudeUsageWidget`, its WebKit, HTTP storage, cache and temp folders and its preferences were deleted (Claude Code's own Keychain item was not touched). He then installed v0.4.2 from the released DMG on that clean Mac and reported "Looking good. Works so far!". Which of the five checks he ran is not recorded.

Next steps for whoever picks this up cold:
- Open follow-ups are Linear issues, not this file. HQ-142: the review notes deferred from v0.3.0 and v0.4.0, and what has never been verified on a real Free or Pro account or on macOS 13. HQ-143: v0.5.0, remove the embedded login once the browser route has proven itself. Older backlog: HQ-114 launch at login, HQ-118 usage notification, HQ-119 tooltip. Rahul's call: HQ-116 Apple Developer Program.
- GitHub was cut down to the latest release at Rahul's request on 2026-10-12. Whether that is a standing policy was not asked. Before deleting the previous release when the next one ships, ask him.
- Drive the built app through the changed flow before tagging (now a rule in `CLAUDE.md`).
- No built copy of the app is kept anywhere on this Mac outside `/Applications`. Build with `xcodegen generate`, then `xcodebuild`. Xcode 27 and xcodegen have been on this Mac since 2026-10-12.
- The working ledgers of both plans were deleted with their workspaces. The specs and plans in `docs/plans/`, this log and Linear are the record.

## 2026-10-12 20:07 PT

v0.4.2 released and everything older removed, at Rahul's request ("only the latest one is there, and no old version exists"). Release: https://github.com/HQ-RSL-A/claude-usage-widget/releases/tag/v0.4.2 (merge `b21133b`, 153 tests green locally and on CI, DMG attached). Then deleted from GitHub: releases v0.1.1, v0.1.2, v0.2.1, v0.3.0, v0.4.0, v0.4.1 with their DMGs, tags v0.1.0 through v0.4.1, and the merged leftover branch `v0.3.0-sign-in-for-anyone`. GitHub now has one branch (`main`), one tag and one release (`v0.4.2`). Commit history is untouched; the commits the old tags pointed at, should one ever be needed again: v0.1.0 `370ce1b39e22`, v0.1.1 `7a9ee1f6a895`, v0.1.2 `42f07e9eddb3`, v0.2.1 `9894900eff2f`, v0.3.0 `e3ae2503c4a7`, v0.4.0 `7c0e5ede7f23`, v0.4.1 `20a6a086e926`. Also deleted every copy of the app on Rahul's Mac: the running build and the repo's `build/` folder, a v0.3.0 app and the v0.3.0 and v0.4.0 DMGs sitting in the Trash, and the session's build folders. A Spotlight and file sweep found none left. Not deleted: the widget's saved data (Keychain item `io.rsla.ClaudeUsageWidget`, WebKit and cache folders), so a fresh install of v0.4.2 comes up signed in.

## 2026-10-12 20:03 PT

v0.4.2 (released the same evening, see the entry above). Rahul asked that a click anywhere outside the open popover put it back in the menu bar. Reproduced first on v0.4.1 by driving the real app through Accessibility: status item pressed, empty menu bar clicked, popover still open. Cause: `.transient` does not dismiss for an accessory app that is never active. Fix: `OutsideClickDismisser` with a global mouse-down monitor, armed while the popover is shown. 153 tests. Verified on the built 0.4.2 app the same way: closes on an outside click (twice in a row, so the monitor re-arms), stays open on a click inside, and the status item still closes it.

## 2026-10-12 19:49 PT

v0.4.1 (merged to `main` and tagged `v0.4.1` the same evening; HQ-140). Rahul's first browser sign-in on v0.4.0 ended on claude.ai with "Authorization failed / Invalid request format". Findings: the authorize URL the app builds loads the consent screen in every encoding tried (the app's `%20` and unencoded `redirect_uri`, the spike's form encoding, and mixes), so the URL format is not it. The one semantic difference from the 2026-10-12 spike that worked is the `state` value: the app sent 16 random bytes (22 characters), the spike 32 characters. Changed `PKCE.randomState()` to 32 bytes (43 characters), test first. 146 tests. Confirmed by Rahul's retry on the 0.4.1 build: Authorize went through and the callback page rendered "Signed in to Claude Usage Widget. You can close this tab." v0.4.0's browser route is broken for everyone; its Claude Code route and in-app route are unaffected. Lesson: the spike proved the flow with a 32-character state and the app then shipped a shorter one that no test or manual pass exercised before the tag.

## 2026-10-12 16:31 PT

v0.4.0, sign in through the browser (merged to `main` and released 2026-10-12: https://github.com/HQ-RSL-A/claude-usage-widget/releases/tag/v0.4.0; CI tests green on the runner; HQ-139, HQ-117, HQ-113 closed). Usage now comes from Anthropic's OAuth usage endpoint with a bearer token. Three identity routes in order: the widget's own token (browser sign-in with PKCE, localhost callback, refreshed before its 8-hour expiry), Claude Code's token read from its Keychain item (one consent prompt, never refreshed by us), and the v0.3.0 web session as fallback and upgrade path. Spike 2026-10-12 proved the flow end to end; Cloudflare only rejects anonymous User-Agents. 145 tests. Spec: `docs/plans/2026-10-12-v0.4.0-browser-sign-in-design.md`. Plan: `docs/plans/2026-10-12-v0.4.0-implementation-plan.md`. Linear: HQ-139. Fresh whole-branch review: 0 Critical, 5 Important, all fixed with tests first (web-session retry ownership, Keychain prompt once per launch, Claude Code expiry message and 5-minute recheck, Sign Out always wipes the old cookies, HTTP failures during a launch refresh are unreachable not signed out), plus one spec deviation fixed (browser sign-in no longer re-enables Claude Code's token); 15 minors deferred. Manual pass (plan Task 9): pending Rahul.

## 2026-10-12 15:23 PT

v0.3.0 review fix pass. A fresh whole-branch review found no Critical and four Important findings, all fixed with tests first: a poll finishing after sign-out could flip the app to "Session expired" (service identity guards, `sessionDidExpire()` ignored unless signed in); the API client never recovered after WebKit killed its content process (`webViewWebContentProcessDidTerminate`, reload after a bridge failure); no automatic retry from "unreachable" (now every 60 s); no tests on the popover rows (six added); tests touched the real cookie store (`.nonPersistent()` injected). 82 tests. Manual pass so far: Google OAuth popup stalls at its final redirect (known HQ-117, popup closed by hand); email code sign-in still to be run. Finding worth a decision: `api.anthropic.com/api/oauth/usage` returns the same buckets with the OAuth token Claude Code stores in Keychain, so a v0.4.0 could sign in through the real browser (autofill, passkeys) or reuse that token with no sign-in at all (Linear decision issue filed).

## 2026-10-12 15:03 PT

v0.3.0, sign-in for anyone (merged to `main` as PR #1 and released the same day: https://github.com/HQ-RSL-A/claude-usage-widget/releases/tag/v0.3.0; HQ-112, HQ-115, HQ-137 closed). Auth is proven by `/api/organizations` instead of cookie presence; the chat org is picked by the `lastActiveOrg` cookie (API console orgs never selected); every usage bucket is optional and the popover builds rows from the response; the login window closes only on API confirmation (HQ-112); expiry is detected on the next poll and opens the login window once (HQ-115); version string is real (`MARKETING_VERSION`); unit tests run in CI (`.github/workflows/test.yml`, 71 tests). Verified live: a missing session is HTTP 403 with `error_code: account_session_invalid`, not 401. Spec: `docs/plans/2026-10-12-v0.3.0-sign-in-for-anyone-design.md`. Plan: `docs/plans/2026-10-12-v0.3.0-implementation-plan.md`. Linear: HQ-137 (In Progress), comments on HQ-112 and HQ-115. Manual pass (plan Task 8): pending Rahul. Pending Rahul: manual pass, merge, push, tag `v0.3.0`.
