# 🎬 MovieTier

**English** | [한국어](README.ko.md)

**Rank every movie you've watched, from S to F, and share your tier list.**

> Personal project · Flutter (iOS & Android) · Solo developer · In development (pre-release)

---

## Screenshots

| Home | My Tier | Movie Detail | Export |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/en/home.jpg" width="200"/> | <img src="screenshots/en/my_tier.jpg" width="200"/> | <img src="screenshots/en/detail.jpg" width="200"/> | <img src="screenshots/en/export.jpg" width="200"/> |

---

## About

MovieTier is a mobile app for movie fans who want more than a star rating.
Users place each movie they have watched into a tier (S, A, B, C, D, F), order movies within each tier,
write one-line reviews, and export their tier list as an image for Instagram.

I designed and built the whole app on my own: product planning, UI, the Flutter client,
the Supabase backend and the legal and consent flows needed for store release.

---

## Key Features

- **Tier ranking:** Place movies into S–F tiers and reorder them within each tier
- **Movie search and discovery:** Trending, popular, now playing, upcoming and genre lists from the TMDB API,
  with release dates matched to the user's country (detected automatically, or picked by the user)
- **Search in any language:** Find a movie with a Korean or an English title, whatever the app language
  (e.g. `기생충` in the English app, `Parasite` in the Korean app)
- **Movie details:** Runtime, genres, director, top cast and official trailer
- **Reviews and watchlist:** One-line reviews and a "want to watch" list
- **Image export:** Tier lists, Top 3 and yearly recaps rendered as Instagram Story (9:16) or Feed (4:5) images,
  with automatic multi-slide splitting for large lists
- **Badges:** 48 badges earned from viewing habits (genres, classics, long movies, S-tier picks and more),
  with levels, grades and progress, a badge inventory, up to 4 pinned badges on the profile
  and a pop-up when a new badge is earned
- **Korean and English:** The whole app, legal documents and iOS permission messages in both languages,
  following the device language on first launch and switchable in settings
- **Social login:** Kakao and Google sign-in (Apple in progress), with a guest mode before login
- **Offline-first:** The app works offline and syncs when the connection returns

---

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Flutter 3.47 (pinned with FVM), Dart 3 |
| State management | Riverpod (migrating screen by screen) |
| Local database | Isar |
| Backend | Supabase (Auth, PostgreSQL, Realtime, Edge Functions) |
| Edge Functions | TypeScript (Deno) |
| Networking | http, TMDB REST API |
| Localization | flutter_localizations, gen-l10n (ARB files, Korean / English) |
| Security | Row Level Security (RLS), private Realtime channels, envied (obfuscated environment variables) |
| UI | flutter_screenutil, google_fonts, lottie, cached_network_image, flutter_svg |
| Sharing | screenshot, share_plus, saver_gallery |
| Testing & CI | flutter_test, GitHub Actions |

---

## Architecture

```mermaid
flowchart LR
    UI[Flutter UI] --> Local[(Isar local DB)]
    UI --> TMDB[TMDB API]
    Local <-->|incremental sync| Supabase[(Supabase PostgreSQL)]
    UI <-->|OAuth| Auth[Supabase Auth<br/>Kakao · Google]
    UI <--> Riverpod[Riverpod providers]
    Riverpod --> Local
    Riverpod --> TMDB
    Supabase --> Realtime[Realtime<br/>private force-logout channel]
    Supabase --> Cron[pg_cron<br/>scheduled cleanup]
    UI --> Legal[GitHub Pages<br/>legal docs KO / EN]
```

---

## Technical Highlights

**1. Offline-first incremental sync**
- Every change is saved to the local Isar database first, so the app works without a network.
- Changed records are marked as "dirty" and only those are uploaded when the connection returns.
- Deletes use tombstones (a deleted flag and timestamp) so removed movies do not reappear after the next sync.
- Local edits that are not uploaded yet always win: an edit made while a sync is running is never overwritten
  by the upload result or by server data, and a sync requested during a sync runs again right after it.
  These conflict rules are pure functions covered by unit tests.
- Failed syncs retry automatically with exponential backoff (2s → 4s → 8s → 16s → 32s, up to 5 tries, with jitter),
  and each server request has a 15-second timeout so one stuck request cannot block later syncs.
  Auth errors are not retried; they sign the user out as before.

**2. Single active session across devices**
- When a user signs in on a new device, the other device is signed out in real time
  through a Supabase Realtime broadcast.
- The broadcast uses a **private channel** protected by RLS policies on `realtime.messages`,
  so users can only listen and send on their own channel. Public channel access is turned off for the project.
- A device that receives the signal does not trust it blindly: it compares its local session ID with the server
  and signs out only if they differ, so a fake signal cannot log anyone out.
- The app also checks the active session on launch and on reconnect, so a missed signal is still handled.
- Token-refresh timing errors on the realtime channel are retried automatically.

**3. Image export for social media**
- Tier lists are rendered as fixed-size images (1080×1920 for Story, 1080×1350 for Feed).
- Large tier lists are split into high-resolution slides so posters stay readable.
- Saving to the gallery handles Android version differences in storage permissions.

**4. Store-ready legal and consent flow**
- Terms and privacy policy are loaded from Supabase first (per language, with Korean as a fallback),
  then from a local cache, then from bundled assets if the network is slow or offline.
- The full documents are published in Korean and English on GitHub Pages, and the app opens the one
  that matches the app language.
- The terms sheet appears only once, for new accounts: after OAuth sign-in the server says whether the user
  has already agreed, so returning users and new devices skip it.
- If a new user declines, the account is deleted right away (profile and auth user) and the app signs out.
  A scheduled database job (pg_cron) is kept as a safety net for accounts left half-way.
- The privacy policy names the data processor (Supabase) and the storage region (Seoul), and states
  how long backups are kept after deletion.

**5. Database security with RLS**
- Row Level Security is enabled on every table, and policies limit each user to their own rows (`auth.uid()`).
- Cleanup functions that delete data run only on the server (scheduled pg_cron jobs): execute permission is
  revoked from app users. The cleanup Edge Function only runs with a secret header.
- Database functions pin their `search_path`, following Supabase security advisors.
- The database schema, triggers and RLS policies are version-controlled as SQL migration files.

**6. State management with Riverpod (incremental migration)**
- Shared data moves from global variables and manual reloads into Riverpod providers, one screen at a time.
- The watchlist watches the local database (Isar `watch` → `StreamProvider`), so it updates automatically
  when a movie is added or removed anywhere in the app.
- The home movie list (filters, pagination, loading and error states) lives in a `Notifier`.
  The API is injected, so the logic is unit tested with a fake, including a 3-second retry cooldown
  and ignoring late responses when the user switches filters quickly.
- Rule of thumb: shared data → providers, screen-only UI state (expanded, dragging, selected chip) → `setState`.

**7. Fast and smooth startup**
- Measured each startup step with timing logs, then removed a network wait (~1.2s) that blocked the first frame
  and a leftover 1.5s artificial delay.
- The native splash (dark purple + app icon) stays with `preserve`/`remove` for at least 1s,
  so there is no white flash or second loading screen.
- The first page of the home list is prefetched during the splash. If it is not ready at 1s,
  the splash waits up to 2s; after that the home screen shows a skeleton instead of a long splash.
- Loading states use skeletons and fade-in posters instead of spinners, and the grid loads smaller (w342) posters.

**8. Localization (Korean / English) and regional data**
- About 520 strings across 77 files were moved into ARB files (gen-l10n), screen by screen,
  with a test that checks both ARB files have the same keys and placeholders.
- The app language follows the device on first launch and can be changed in settings; screens, TMDB data
  and cached movie details switch to the new language without restarting.
- Saved movie details remember which language and country they were fetched for, and are refreshed
  when either changes.
- The release-date country is detected from the network and time zone (or picked by the user), and
  one tested rule picks the right regional release date and marks re-releases.
- **Cross-language search:** the app detects whether the query is Korean or Latin text. When it differs from
  the app language, it searches TMDB in both languages at the same time, keeps the order of the
  query-language results and shows the app-language titles. The result filter also checks the original
  title and the query-language title, so `기생충` finds *Parasite* in the English app and `Parasite`
  finds *기생충* in the Korean app.

**9. Badge system**
- 48 badge kinds defined in one enum, with thresholds kept in a single rules file and tested at the boundaries.
- Earned badges are stored permanently on the server (`earned_badges` jsonb), so a badge stays earned
  even if the user later deletes the movies that unlocked it.
- New badges are detected after each edit (with a silent first baseline so existing users are not flooded),
  and shown in a centered pop-up that waits until the keyboard is closed.
- Users can pin up to 4 badges on their profile (`text[]` column with a max-4 check) and reorder them.

**10. From guest to signed-in account**
- The app works fully before sign-in. When a guest signs in, sync is paused until their guest records are merged,
  because the first sync used to upload guest edits first and overwrite the account's tier, rank and review.
- Merge rules are a pure, tested function: account tier and rank win; an empty account review is filled from
  the guest; guest-only movies go to the end of each tier (guest order kept); guest delete traces are dropped.
- If the account is empty or nothing overlaps, records are merged automatically with a toast. Otherwise a sheet
  shows the counts and the rules (details expandable) and asks "Add to account" or "Use account records only".
  A pending flag survives app restarts, so the decision is never skipped.
- Declining the terms during sign-up returns to guest mode and keeps the guest records.
- Guests are asked to sign in before exporting an image (so their nickname appears); if they continue,
  the image shows the app name instead.
- Starting the app offline keeps the signed-in state: the terms check is skipped and retried on reconnect,
  and the profile uses the last known result instead of showing "Guest".

**11. Pre-release code review and fixes**
- Reviewed the main flows (add → tier → reorder → review → delete → sync) against the code and the database
  schema before release, and fixed what was found, each on its own branch with tests:
  - **Sign-up blocker:** every new profile was inserted with the same placeholder nickname under a `UNIQUE`
    constraint. If the app's nickname update failed (RLS hides other profiles, so the "is it taken?" check
    always said no), the placeholder stayed and every later sign-up would fail. Fixed in the database
    (insert `NULL`) and in the app (retry with a number suffix on unique violation, and repair on next launch).
  - **Rank gaps and collisions** when changing a movie's tier, and **drag to the right** needing one extra slot.
    Ranking rules now live in `TierRanking` with tests.
  - **Review safety net:** the review is also saved when leaving the screen, only if it changed.
  - **API key in logs:** network error messages included the full TMDB URL; the key is now masked as `api_key=***`.

**12. Splitting the main screen**
- The My Tier screen was split in three small steps with no behavior change (793 → 419 lines):
  pure logic (filters, layout, undo snapshot) → `MyTierController` for data changes → UI widgets.
- The controller saves through a small `MyTierStore` interface, so tests swap in a fake instead of the database.
- In edit mode the bottom tab bar is replaced by the "Delete N" bar, so it never covers the tier list.

**13. Automated tests and CI**
- About 280 unit and widget tests: export page splitting, badge rules, badge tracking and pinning,
  nickname generation, tier ranking (delete, undo, drag, tier changes), the My Tier controller with a fake store,
  server data mapping, sync conflict rules, retry backoff, guest merge rules, providers, regional release dates,
  cache refresh, ARB consistency, cross-language search merging, splash timing and widgets.
- GitHub Actions runs `flutter analyze` and `flutter test` on every push, with dummy environment values only.
- Work is done on short-lived branches and merged into `main` through pull requests after the checks pass.

**14. Secret management**
- API keys (Supabase and TMDB) are kept out of the repository using environment variables with obfuscation (envied).
- Network error logs mask the TMDB key, and release builds disable debug logs.

---

## What I Did

- Planned the product and designed the UI and user flows
- Built the Flutter app for both iOS and Android
- Designed the Supabase database, authentication and realtime session logic
- Wrote RLS policies and SQL migrations for the database schema
- Wrote unit tests and set up CI with GitHub Actions
- Introduced Riverpod step by step and measured and improved startup time
- Localized the whole app into Korean and English, including legal documents and cross-language search
- Designed the badge system (rules, permanent history, inventory and pinned badges)
- Upgraded Flutter 3.24 → 3.47 with FVM to support iOS 26 devices
- Designed the guest-to-account merge flow and its rules
- Ran a pre-release code review and fixed the findings, including a database issue that could block all new sign-ups
- Refactored the main screen into a tested controller and smaller widgets
- Wrote a Supabase Edge Function in TypeScript
- Prepared the privacy policy and terms of service for store submission

---

## Status and Next Steps

**Done**
- [x] Core features: tier ranking, search, details, reviews, watchlist, export, badges
- [x] Social login and offline-first sync
- [x] Private realtime channel and database schema / RLS policies managed as SQL migrations
- [x] Unit tests for core logic and CI with GitHub Actions
- [x] Tests for sync conflict rules, providers and widgets
- [x] App icon, native splash and faster startup
- [x] Regional release dates (auto-detected or user-picked country)
- [x] Korean / English localization, app language setting and cross-language search
- [x] Badge expansion: levels, inventory, pinned badges, earned pop-up and permanent history
- [x] Legal documents in Korean and English, terms only for new accounts, immediate deletion on decline
- [x] Flutter upgrade with FVM
- [x] Sync retries with exponential backoff and request timeouts
- [x] Guest records merged into the account on sign-in; offline launch keeps the signed-in state
- [x] Pre-release code review fixes (sign-up blocker, rank gaps, drag direction, review safety net, key masking)
- [x] My Tier screen split into controller and widgets; app ID set to `app.movietier`

**Next (in order)**
- [ ] Sign in with Apple (required on iOS when other social logins are offered)
- [ ] Release setup: Android release signing key, crash reporting (Crashlytics or Sentry),
      store privacy labels
- [ ] Move the tier list to Riverpod and remove the remaining global lists
- [ ] Integration tests and automated release builds (CD)
- [ ] App Store and Google Play release

---

## Note

The source code is private until release. Access can be shared on request for hiring purposes.

This product uses the TMDB API but is not endorsed or certified by TMDB.
