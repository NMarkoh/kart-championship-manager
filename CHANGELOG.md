# Changelog

All notable releases of **LapDash** *(formerly Go Kart Championship Manager)* are documented here.
Versions marked **(Pre-release / Unstable)** are pre-`1.0.0` or pre-release snapshots intended for testing; versions marked **(Stable)** are production-ready releases.

---

## [v0.10.1] - 2026-12-16 (Pre-release / Unstable)

### Added
- **Home Paddock Quick Jumps**: Added date-independent **Pinned** and **Recently Visited** championship cards on Home with 1-click **Rounds** and **Standings** actions, plus direct league tab jumps.
- **Championship Standings Poles & Header Sorting**: Added a **Poles** column to Championship Standings alongside clickable column header sorting across **Pos**, **Driver**, **Net Pts**, **Gross**, **W**, **Pod**, **Poles**, **FL**, and individual round columns, with muted zero values (`0`) for `W`, `Pod`, `Poles`, and `FL` to highlight real leaders.
- **Privacy-Safe Navigation Analytics**: Added a lightweight, anonymous navigation and session-save diagnostics foundation without collecting personally identifiable information.

### Changed
- **Flat Command Strip Navigation**: Introduced a single consistent back button, desktop `LAPDASH / League / Championship` breadcrumbs, a mobile league switcher + menu drawer, a single-row non-wrapping League command strip (`Overview`, `Championships`, `Drivers`, `Tracks`, `Settings`), and eliminated stacked headers on League Tracks.
- **Mobile Tables & Readability**: Upgraded race, round, standings, and roster tables to full-bleed layouts on mobile (`< 640px`) with a 3-column mobile race results layout, non-wrapping tabular numbers for lap times, positions, and points, natural multi-line title and name wrapping, and visible mobile button labels.
- **Complete French (`fr-CA`) Coverage**: Translated all remaining workspace, roster, session, stewarding, and track modals and tabs, and refined French copy to natural Quebec karting terminology.

### Fixed
- **Scoring & Stats Accuracy**: Counted qualifying fastest laps in `FL` and applied consistent race-with-fallback `W` and `Pod` rules for qualifying-only rounds across Championship Standings, Round Totals, Driver Career Stats, and Adaptive Scoring.
- **Track Detail Layout Badges**: Stacked season, direction, and custom layout badges beneath the layout title on Track Detail views to prevent badge overlap.

---

## [v0.10.0] - 2026-12-15 (Pre-release / Unstable)

### Added
- **Adaptive League Scoring (`#264`–`#267`)**: Added an optional Adaptive League Scoring mode alongside Traditional Points with 3 one-click league presets (*Balanced Occasional*, *Pure Wheel-to-Wheel*, *Commitment*), fine-tune sliders (*Counted Races %*, *Regular Attendance Bonus %*, *Opponent Strength Weighting*, *Lap-Time Pace Credit*, and optional *Planned Season Races*), gradual cumulative best-slot + tapering bonus aggregation, trackside **Score to Beat** cues on Standings & Paddock Pass, and expandable per-session weight/field/pace breakdowns.
- **Client-Side Timing Sheet Importer (`#98`)**: Added zero-upload CSV, TSV, and HTML timing-sheet parsing with column auto-detection, fuzzy driver matching, saved league driver aliases, and a diff preview modal before applying results.
- **Per-Class Standings Scoring, Reverse Grid & CSV Export (`#108`)**: Added independent per-class standings scoring (`scoreByClass`), **Copy Grid from Session** with optional reverse-grid ordering, and RFC-4180 CSV exports for standings and sessions.
- **Broadcast-Grade Shareable DriverCard & Podium Exports (`#109`, `#272`)**: Added 1-tap `1080×1080` square and `1080×1920` story PNG card generation (with official LapDash branding, Web Share + download fallback, and adaptive decimal support) for Podiums and DriverCards.
- **Lap Consistency, Points Progression & Head-to-Head Rivalries (`#101`)**: Added a Championship Analytics tab featuring Lap-to-Lap Consistency scoring, a pure-SVG cumulative Points Progression chart, and Head-to-Head Rivalry comparisons.
- **Mutual Friends List & Rivalry Quick-Compare (`#193`, `#269`)**: Added friend requests, mutual friendships, driver profile friend actions, Quick Rivalry deep-linking, and an accent-harmonized pending requests badge on Account tabs across Light & Dark modes.
- **Zero-Friction Invite Onboarding (`#102`)**: Added unauthenticated `/invite/:orgId/:code` league previews with 1-tap Google or instant username join and automatic invite redemption.
- **Global Track Directory Filters, Community Submissions, Thin Links & SVG Silhouettes (`#55`, `#110`, `#147`)**: Converted imported Global Tracks to read-only Thin Links with explicit Unlink support, added region & fleet-type filters, community Track Submissions + admin review queue, per-layout league lap records, and vector SVG track silhouettes.

### Changed
- **Pit-Board Duotone Icon System (`#273`, `#268`)**: Centralized 16 custom motorsport duotone SVG icons into a reusable icon system across `user-app` (replacing generic inline SVGs including the Settings tab icon).
- **Floating Specular Rail Navigation (`#271`)**: Upgraded `[ldSlidingTabs]` navigation strips to a borderless transparent floating style with bold active labels, high-contrast active duotone icons, and a `2px` sliding accent rail while keeping segmented toggle controls solid.
- **Compact Mobile Leaderboards (`#270`)**: Compacted Championship Standings and Track Lap Records tables on narrow mobile viewports so Position, Driver, Class/Stats sublines, and Net Points fit cleanly without wide horizontal scrolling.
- **UX Simplification & De-Boxed Championship Stats (`#196`, `#198`)**: Streamlined Championship detail headers with hairline stat strips, single-surface tables, and progressive disclosure.

---

## [v0.9.2] - 2026-12-14 (Pre-release / Unstable)

### Added
- **Round Total Summary Table for Completed Rounds (`#255`)**: Completed rounds now include a read-only **Round Total** summary view (auto-selected by default) ranking participating drivers by combined round points, per-session points breakdown, Fastest Lap / Pole bonus indicators, Championship Standings countback tie-breakers, and a Driver Class filter when 2+ classes exist.

### Changed
- **Unified Session Header Dropdown (`#256`)**: Replaced the separate horizontal session selector pill bar with a unified header title dropdown showing full session names (plus `Round Total` on completed rounds) and moved `+ Add Session` beside `Protest` / `...` for managers.
- **Sub-Navigation & Filter Pill Hover Polish (`#257`)**: Replaced background-fill hover boxes on unselected sub-navigation tabs, segmented toggles, and filter pills with subtle text/icon color brightening and a `1px` upward hover lift (respecting `prefers-reduced-motion`).

### Fixed
- **Cross-Device Favorite Championships Sync (`#258`)**: Persisted pinned/favorite championships to each user's Firestore account (`favoriteChampionshipKeys`) with optimistic local caching and one-time `localStorage` migration so pinned seasons follow drivers across devices and browsers.
- **Clarified Session Results Penalty Columns (`#259`)**: Renamed edit-mode `+Pos` / `+Sec` headers to **Pos Pen** / **Time Pen** with steward tooltips and collapsed read-only penalties into a single **Penalty** column that stays hidden when no entries have penalties.

---

## [v0.9.1] - 2026-12-13 (Pre-release / Unstable)

### Added
- **Drag-and-Drop Session Results Reordering (`#250`)**: Replaced repeated `↑` / `↓` clicks with a touch-friendly `⋮⋮` drag handle (plus keyboard `ArrowUp` / `ArrowDown` support) and mode-aware live renumbering (`gridPosition` for upcoming grids; `finishPosition` for finished drivers in live/completed sessions).
- **Auto-Fill Finish Positions & 1-Click Ranking (`#251`)**: Auto-fills missing `finishPosition` values from current table order when marking a session completed (preserving manual positions and keeping `DNF`/`DNS`/`DSQ` unranked), plus **Finish from Order** and **Rank by Best Lap** edit toolbar actions.
- **Tap-to-Finish Checkered Flag Mode (`#252`)**: Added a mobile-first trackside finish recorder modal with large tap-friendly driver cards, `Finish` / `DNF` / `DNS` / `DSQ` tap modes, Undo/Reset controls, and live podium preview.
- **Session Laps, Total Time & Toggleable Gap / Int Splits (`#253`)**: Exposed `Laps` and `Total Time` (`mm:ss.mmm`) inputs and a clickable `Gap` / `Int` split column with penalty-adjusted race timing, Qualifying best-lap deltas, and hybrid `+N Lap(s)` formatting.

### Changed
- **Auto-Synced Linked Global Tracks (`#245`)**: Hydrates linked `OrgTrackDoc` base metadata live from `/global_tracks/{globalId}` at read time while strictly preserving league-local `defaultKartPool`, `lapRecords`, `customLayouts`, and `parityResetAt`, pre-warms linked global docs for offline paddocks, and removes manual **Sync Updates** buttons.
- **Mobile League Driver Table & Overflow Menu (`#246`)**: Replaced mobile driver cards with a compact horizontally scrollable table featuring sticky row actions behind a `...` overflow menu and a dedicated Edit Driver modal.
- **Mobile League & Championship Single-Row Navigation (`#248`, `#249`)**: Kept League sub-navigation tabs, Championship 4-tab navigation, and Stewarding filter pills on a single scrollable row with crisp icons on mobile.

### Fixed
- **Mobile Home Next Up Wrapping (`#247`)**: Allowed League and Championship names in Home **Next Up** cards to wrap cleanly on narrow screens instead of truncating mid-title.

---

## [v0.9.0] - 2026-12-13 (Pre-release / Unstable)

### Added
- **Weight Classes, Driver Ballast & Per-Round Weigh-In (`#96`)**: Added Championship weight classes (`minWeightKg`, `maxWeightKg`, `ballastStepKg`), Roster driver baseline weights, and a per-Round Weigh-In tab calculating required ballast and compliance badges.
- **Cross-Heat Kart Rotation & Kart Parity v2 (`#95`, `#106`, `#228`, `#229`)**: Upgraded `drawKarts()` to avoid repeat karts across sessions within a Round with tight-pool warnings, and added Kart Parity v2 pace-delta charts with Round/Championship/League scoping, time-window filters (`Since reset`, `Last 5 rounds`, `All-time`), and non-destructive Fleet Reset dates.
- **Stewarding & Protests Queue (`#97`, `#107`)**: Added `/protests` subcollection schema, O(1) Firestore security rules, Driver protest submission from Sessions, and a Stewarding Queue UI for reviewing and resolving protests.
- **Personal Home (Paddock) Hub & Unified Explore Hub (`#218`, `#227`)**: Added Personal Home (`/`) featuring a Favorite Championships carousel with 1-tap pinning, Next Up schedule & quick RSVP cards, Steward/Host attention badges, and My Leagues, alongside a unified Explore hub with Leagues and Global Tracks tabs.
- **Dedicated Championship Shell & Full-Width Round/Session Workspace (`#215`, `#216`, `#217`)**: Added a dedicated Championship layout with breadcrumb switcher and 4-tab navigation, reworked the Championships tab with Active cards and compact lists, and upgraded Rounds & Sessions into a full-width workspace with swipeable cards and overflow menus.
- **Round & Session Custom Scoring Override UI (`#238`)**: Added per-Round and per-Session scoring rule override editors directly inside Championship Rounds and Sessions.
- **League-Local Unofficial Track Layouts, Suggest-a-Layout Queue & Season Tags (`#241`, `#242`)**: Added league-local unofficial track layouts, a moderated Suggest-a-Layout review queue, and optional season tags with filtering on `TrackLayout`.
- **Optional Real Name App-Wide with Per-League Enforcement (`#235`)**: Made real First and Last Name optional globally while allowing Leagues to enable `requireRealName` with join/RSVP gates and reminder banners.
- **Auth Form Polish (`#236`)**: Added confirm-password validation, password visibility toggles, and clean Tab focus order across sign-in and registration forms.
- **Offline Paddock Auto-Cache (`#220`)**: Preloads active Championships, Rounds, Sessions, Reservations, Drivers, and Tracks for member Leagues with an Account Settings toggle for offline trackside use.
- **Configurable `maxActiveChampionships` Plan Limit (`#195`)**: Enforced active championship limits per League plan tier and synced Free plan defaults.

### Changed
- **Global Deboxed Icon Buttons & Navbar User Name Styling (`#226`, `#234`)**: Standardized deboxed icon buttons across the app and refined the main navbar user name treatment.
- **Round Modal & Session Overflow Menu (`#239`, `#240`)**: Moved Create / Edit Round forms into `ModalShellComponent` and consolidated Session edit/delete actions into the Session overflow menu.

### Fixed
- **Driver Career Stats on My Profile (`#214`)**: Aggregated real career starts, wins, podiums, and fastest laps across claimed League Driver profiles.
- **Session Results Sorting, Auto-Promotion & Scoring CSV Validation (`#219`, `#237`)**: Sorted session results strictly by finish position on save and load, auto-promoted recorded sessions, and added validation for scoring CSV presets.

---

## [v0.8.4] - 2026-12-09 (Pre-release / Unstable)

### Fixed
- **Landing Page Kinetic Animations in Production (`#202`, `#203`)**: Removed `@media (prefers-reduced-motion: no-preference)` wrappers around animation rules in `landing-hero-motion.css` and `landing-motion.css` so Angular's production `ShadowCss` view-encapsulation scoper prefixes all `@keyframes` references (`ldLock`, `daylightRise`, `swipeRight`, `swipeLeft`, `flashRow`, `flipOvertake`) while keeping `@media (prefers-reduced-motion: reduce)` overrides intact.

---

## [v0.8.3] - 2026-12-07 (Pre-release / Unstable)

### Added
- **Waitlist FIFO Queue & Manual Payment Tracker (`#93`)**: Auto-waitlisting on full Rounds in strict FIFO order (`createdAt`), highlighted open-spot promotion prompts, 1-click **Promote** & `Unpaid`/`Pending`/`Paid` toggles for Hosts and Stewards, Reservation cutoff deadlines (`rsvpDeadlineAt`), entry fee notes (`entryFeeNotes`), and confirmed-only starting grid sync.
- **Driver Paddock Pass (`#94`)**: Mobile-first trackside card on upcoming Rounds for linked Drivers showing Reservation status, waitlist position, payment badge, entry fee instructions, League Track & Google Maps link, chronological Session timetable, Driver class, and per-session assigned kart number.
- **League Avatar & Admin Branding Moderation (`#181`)**: Shared `LeagueAvatarComponent` (`ld-league-avatar`) with `https://`-only URLs and initials fallback across `/leagues`, the League workspace header, and League Settings live preview; removed `bannerUrl` input; added Platform Admin one-shot **Clear Branding** and **Force Private** moderation actions backed by tightened `firestore.rules`.
- **Inline Championship Switcher (`#187`)**: Accessible dropdown in the Championship header to jump directly between Championships within the same League while preserving permitted tabs.
- **User-Facing `/changelog` Page (`#185`)**: Bilingual EN/FR release notes with audience filter pills (**Drivers**, **Hosts & Staff**, **Everyone**) linked from all LapDash version badges.

### Changed
- **Machined Daylight Liquid-Glass Polish (Rounds 11–21)**: Refined borderless two-tier liquid glass contrast, typography, and Aero-Slash × Liquid Optics interactive controls across `user-app`.

### Fixed
- **Offline Create/Edit Modal Queued Writes (`#170`)**: Wrapped Firestore writes with `commitOrQueueOffline` so Round, Session, Roster, Track, Championship, and Reservation forms close immediately and toast offline-queued status while `persistentLocalCache` saves locally.

---

## [v0.8.2] - 2026-12-06 (Pre-release / Unstable)

### Added
- **Machined Daylight Design System & Light/Dark/Auto Display Modes (`#158`–`#162`, `#174`–`#178`, ADR 0005)**: Replaced Arcade Paddock with the sharp-angled Machined Daylight design language across `user-app` and `platform-admin`, added per-device `DisplayModeService` (`light` / `dark` / `auto`) with navbar toggle and `localStorage` persistence, bundled self-hosted fonts (`Barlow Condensed`, `Inter`, `JetBrains Mono`), added dual-mode accent preview in Platform Admin, and completed UI polish across `/leagues`, League Overview, Championships, Tracks, and Roster.
- **Offline Paddock PWA (`#91`)**: Added `@angular/service-worker`, Firestore `persistentLocalCache` for offline resilience at low-signal karting tracks, and an offline status banner.
- **Event Reservations Schema & Security Rules (`#92`)**: Added waitlist, manual `paymentStatus`, RSVP deadlines, and backward-compatible Firestore security rules on event opt-ins.
- **Global Real Names, Guided Region Picker & Admin User Fields**: Added real-name profile fields, guided region selector, and expanded user management fields in Platform Admin.

### Changed
- **Retired Classic Landing & Legacy Stylesheet (`#162`)**: Removed the legacy Arcade Paddock landing experiment switcher and `arcade-paddock.css`.

### Fixed
- **Driver Swap/Merge Modal (`#157`)**: Moved the driver swap/merge panel into the shared modal shell so newly registered user accounts can be reliably merged with existing roster drivers.

---

## [v0.8.0] - 2026-12-05 (Pre-release / Unstable)

### Added
- **Public LapDash Landing Page & Entry Flow (`#151`)**: Dedicated dark-mode telemetry landing page at `/` (instant first paint, zero Firestore reads, interactive Standings / Race Pass / Lap Records preview, scroll-triggered reveals, sharp straight-edged motorsport geometry), `/welcome`, `/leagues` (`?create=1` create-league deep link), `/league/:leagueId/*`, and backward-compatible `/org/**` → `/league/**` redirects.
- **Extensible Runtime FR/EN i18n (`#152`, ADR 0004)**: Lightweight signal-based `I18nService`, `t` pipe, and `ld-language-switcher` (`EN | FR`) in `@lapdash/shared-ui`, with bundled `en-CA` and `fr-CA` Quebec karting dictionaries, browser locale auto-detection, and `localStorage` persistence.
- **Brand Lockup & Version Badge**: Reusable `<ld-brand-lockup>` SVG mark inheriting `--arcade-accent`, SVG favicons, and `LAPDASH_APP_VERSION` badge in hero banners.

### Changed
- **LapDash Monorepo Rebrand (`#90`)**: Renamed `@gkcm/*` → `@lapdash/*` and `gkcm-*` → `ld-*` across libraries and UI apps (keeping Firestore `/organizations` and `/events` collection paths intact for live data), updated `user-app` / `platform-admin` titles and metadata, and documented straight-edged `rounded-none` geometry in `docs/design-system.md`.

---

## [v0.7.5] - 2026-12-05 (Pre-release / Unstable)

### Changed
- **Unified Arcade Paddock Design System**: Consolidated `@theme` tokens and `@layer components` primitives (`.paddock-card`, `.paddock-input`, `.paddock-input-sm`, `.paddock-btn-*`, `.paddock-table`) inside `@gkcm/shared-ui`, removed `!important` utility overrides in `user-app`, promoted `EmptyStateComponent` (`gkcm-empty-state`) to `@gkcm/shared-ui`, replaced remaining hand-rolled modals/broadcast strips/search bars with shared primitives, and aligned `platform-admin` with Arcade Paddock tokens and `red-*` error states.

### Fixed
- **Private Organization Visibility on Hub "All" Tab**: Signed-in members now see their private organizations alongside public and closed organizations under the **All** tab (with deduplicated counts matching the Hub hero stat), while **Public** and **Closed** filters remain strictly isolated.
- **Organization Ownership Quota Reconciliation (`ownedOrgIds`)**: Added an on-demand Admin SDK reconciliation script (`scripts/reconcile-owned-orgs.mjs`), updated Platform Admin plan sync to match organizations by `ownerUid`, added drift indicators and a **Sync Owned Orgs** action in Platform Admin, and updated Firestore Security Rules and schema tests to permit Platform Admin `ownedOrgIds` reconciliation.

---

## [v0.7.4] - 2026-12-03 (Pre-release / Unstable)

### Added
- **Dedicated Track Detail Page**: Full circuit profiles with layout specifications, rental/fleet kart models, venue amenities, and per-layout/class track lap records.
- **Unified Organization Settings & Manage + Account-Owned Plan Tiers**: Consolidated general metadata, branding, join requests, invites, and staff management with quick-jump anchors and account-owned plan tiers (`free`, `pro`, `venue`) synced across owned organizations.
- **Driver Claiming Overhaul & Staff Merge**: Approve-and-link join requests, single-use driver claim invite links, and staff driver merge/swap workflows that preserve race history.
- **Time-Limited & Unlimited-Use Organization Invites**: Support for configurable expiration windows and unlimited-use invite links with automatic driver roster entry creation on redemption.
- **Global Accent Theme Presets & Org Color Picker Parity**: Curated Arcade Paddock theme presets in Platform Admin and matching organization-level accent customization.
- **Persistent Org Navigation & Visual Polish**: Persistent organization header and navigation inside championship views, engraved `P1`–`P3` podium medals, and full-click interactive cards.

### Changed
- **Shared UI & Feature Modularization**: Bootstrapped `@gkcm/shared-ui` primitives and split major feature pages (`account`, `org-hub`, `roster`, `tracks`, `sessions`, `championship-detail`) into focused sub-components.
- **Uniform Track Data Entry & Normalization**: Standardized track surface, layout length, turns, and operating hours inputs and display across both `user-app` and `platform-admin`.
- **Race Control Results Editing**: Gated session result editing behind an explicit Edit toggle, removed numeric input spinners, and added fastest-lap row highlighting.

### Fixed
- **Repository-Wide Layout & Spacing Audit**: Added explicit `:host` display modes across components, moved modals and conditionally-empty blocks out of `space-y-*` containers, removed `<br>` spacing hacks, eliminated duplicate hero footer borders, and raised sticky-header anchor offsets.
- **Legacy Account Hydration & Roster Sync**: Auto-upgraded legacy v1 user documents prior to organization creation, preserved race history on member removal or self-leave, and deduplicated staff/driver lists.

---

## [v0.7.2] - 2026-11-28 (Pre-release / Unstable)

### Fixed
- **Platform Admin Sign-In Diagnostics & Recovery**: Added explicit `auth/unauthorized-domain`, `auth/operation-not-allowed`, and `auth/cancelled-popup-request` error messages, single-flight account hydration during Google OAuth, and profile-error + verification-email resend/refresh controls in the Platform Admin sign-in gate.
- **Global Track Import & Sync Reliability**: Added defensive Global Track normalization (`normalizeGlobalTrackDoc`, `buildOrgTrackFromGlobal`, `normalizeDefaultKartPool`) with guaranteed layout fallbacks, Firestore rules length caps (`defaultKartPool <= 60`), and safe `stats.trackCount` updates when importing or syncing catalog circuits into an organization.

---

## [v0.7.1] - 2026-11-27 (Pre-release / Unstable)

### Fixed
- Normalized legacy user documents during authentication hydration so existing accounts load profile and organization memberships cleanly.
- Refined Firestore security rules for self-upgrade account flows.
- Updated Organization Hub version indicator and status polish.

---

## [v0.7.0] - 2026-11-26 (Pre-release / Unstable)

### Added
- End-to-end QA fixes across race-night workflows, driver link claims, and organization settings.
- Local Firebase Emulator seeding tooling (`npm run seed:emulators`) with deterministic test accounts and sample racing data.

---

## [v0.6.0] - 2026-11-26 (Pre-release / Unstable)

### Added
- **Arcade Paddock UI Redesign**: High-contrast dark motorsport theme with chamfered headers, checkered accents, broadcast podium cards (`P1`–`P3`), and zebra-striped standings tables.
- Public `/tracks` Global Track Directory with `All / Outdoor / Indoor` filtering and circuit spotlight cards.
- Tabbed Account / Profile Hub with career stats (`WINS | POLES | PODIUMS | FL`) and upcoming races overview.

---

## [v0.5.0] - 2026-11-25 (Pre-release / Unstable)

### Added
- Isolated **Platform Admin Console** (`platform-admin`) on a dedicated hosting target with verified Super-Admin guard.
- Organization plan and quota management (`free`, `pro`, `venue` presets and custom limits).
- Global Track Catalog CRUD editor with multi-layout support and CSV/JSON bulk import/export.
- Global theme accent and announcement banner settings.

---

## [v0.4.0] - 2026-11-24 (Pre-release / Unstable)

### Added
- **Racing Operations Core**: Championship CRUD, optional Series grouping, scoring rules editor, and drop-round standings with CSV export.
- Events directory with structured dates and driver RSVP opt-ins.
- Race-night sessions: Quick Edit results grid with live points preview, Kart Draw generator, Paste Results parser, and automatic lap-record recomputation.
- Driver Roster with bulk add, soft-archive, Teams, and 1-to-1 driver claim links.

---

## [v0.3.0] - 2026-11-23 (Pre-release / Unstable)

### Added
- Firebase Auth & Firestore repository layer strictly isolated inside `projects/shared-data`.
- Email/Password and Google sign-in flows with racing username and privacy controls.
- Self-serve Organization Hub supporting public discovery, join requests, private invite links, and scoped staff roles.

---

## [v0.2.0] - 2026-11-22 (Pre-release / Unstable)

### Added
- Canonical domain-split TypeScript contracts (`projects/shared-types`).
- Pure motorsport domain engine (`projects/shared-domain`): standings with drop rounds, tie-breakers, DNF fastest-lap rules, kart draw, lap-time parser, and permissions matrix.
- O(1) Firestore security rules (`firestore.rules`), composite indexes, and automated emulator rules test suite.

---

## [v0.1.0] - 2026-11-21 (Pre-release / Unstable)

### Added
- Initial Angular 19 multi-project monorepo (`user-app`, `platform-admin`, `shared-types`, `shared-domain`, `shared-data`), Tailwind CSS v4, Vitest, and Firebase Local Emulators setup.
