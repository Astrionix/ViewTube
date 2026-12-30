# ViewTube — P0 YouTube Personalized Home Feed Audit

**Date:** 2026-12-30  
**Repo:** `https://github.com/Astrionix/ViewTube.git`  
**Submodules inspected:**
- `MediaServiceCore` @ `7c61fd331a118800e2bf1b70e3ef8fb6661de655`
- `SharedModules` @ `11b65d83fc527ecef3ecf2ee9e842a760f41c989`

**Scope:** Static source-code investigation and transport/rendering fidelity only. **YouTube controls recommendation selection and ranking** — ViewTube cannot independently reproduce or improve its algorithm, so this audit covers only identity, parsing, filtering, caching, and continuation fidelity to what YouTube returns. Per instructions, **no speculative code fixes** were implemented before identifying the live failure.

> **Environment Limitation (Live Capture / Emulator):**  
> `adb devices -l` returned no attached device or emulator in this environment, and no signed-in Google OAuth credentials are available in the workspace. Raw live `/browse` payloads, live renderer-type counts, and before/after emulator counts are therefore **not fabricated** and are marked as **Blocked — requires attached emulator + signed-in session** below.

---

## Executive Summary of Findings

Tracing the full Home feed path from `MobileBrowseActivity` → `BrowsePresenter` → `YouTubeContentService` → `BrowseService2` → `RetrofitOkHttpHelper` → `BrowseResultTV` → `BaseMediaGroup` → `VideoGroup` → `MobileBrowseActivity` uncovered **multiple concrete defects and structural loss points** that can degrade, drop, or stale-serve personalized Home recommendations for signed-in users:

| Severity | Finding | Location |
|---|---|---|
| **P0** | **`RetrofitOkHttpHelper.authHeaders` is NOT cleared on `invalidateCache()`** — switching to signed-out or another account leaves the previous account's `Authorization` and `X-Goog-Pageid` active until the next `checkAuth()` → `syncWithRetrofit()`. | `YouTubeSignInService.java:234-243`, `YouTubeAccountManager.java:268-275`, `RetrofitOkHttpHelper.kt:38` |
| **P0** | **`AppServiceIntCached.invalidateCache()` leaves persisted `visitorData` on disk** — with `sPersistedAppInfoEnabled`, the next `getAppInfoSync()` reloads the old account's persisted `AppInfoCached` (if `< 10 h` old) instead of minting a fresh `visitorData`. | `AppServiceIntCached.java:71-80`, `AppServiceIntCached.java:262-266` |
| **P1** | **Strict TV shelf-only parsing drops non-`shelfRenderer` sections** — `BrowseResultTV.getShelves()` keeps only `shelfRenderer` entries inside `sectionListRenderer.contents`. Any `richSectionRenderer`, `itemSectionRenderer`, `gridRenderer`, `promoShelfRenderer`, or direct video/lockup entries are silently discarded before parsing. | `BrowseHelper.kt:236`, `WatchNextItems.kt:81-84` |
| **P1** | **Aggressive hard-coded Home shelf title filter** — `BrowsePresenter.filterHomeIfNeeded()` drops any Home row whose title contains `"Primetime"`, `"News"`, `"news"`, `"NBA TV"`, `"The Life of a Showgirl"`, `"FIFA World Cup"`, or equals `breaking_news_row_name` / `covid_news_row_name`. | `BrowsePresenter.java:1615-1632` |
| **P1** | **Section-list continuation lacks `continuationItemRenderer` support & falls back to first shelf token** — `SectionListContinuation` only models `continuations: List<ContinuationItem?>?` and falls back to `getShelves()?.firstOrNull()?.getContinuationToken()`. | `WatchNextItems.kt:81-84`, `WatchNextHelper.kt:79-80` |
| **P2** | **Unconditional phone-layer `ShortsFilter` + optional `BaseMediaGroup` legacy Shorts heuristic** — `ShortsFilter` always strips `video.isShorts` on mobile; if `CONTENT_SHORTS_HOME` is hidden in prefs, `BaseMediaGroup` also runs `YouTubeHelper.isShorts()` (which in legacy UI mode drops any video `<= SHORTS_LEN_MS`). | `ShortsFilter.java:9-13`, `BaseMediaGroup.kt:11-22`, `YouTubeHelper.java:141-175` |
| **P2** | **Home `ShelfRenderer` continuation gap for non-horizontal lists** — `ShelfRenderer.getContinuationToken()` reads only `horizontalListRenderer.continuations` (though `Shelf.getContinuationToken()` additionally checks `gridRenderer`). `expandedShelfContentsRenderer` continuations are not modeled. | `WatchNextHelper.kt:132`, `BrowseHelper.kt:299-301` |
| **P2** | **`LockupItem.isEmpty()` silently drops 100%-watched items without a badge** — `getPercentWatched() == 100 && getBadgeText() == null` is treated as empty and removed in `BaseMediaGroup`. | `CommonHelper.kt:267`, `BaseMediaGroup.kt:12` |
| **P2** | **Duplicate suppression uses `Helpers.hashCodeAny` (first non-null ID + `Math.abs`)** — `Video.equals()` compares `hashCode()` and `isMix()` only, risking false collisions and collapsing items that share the same `videoId` across shelves. | `Video.java:257-278`, `Helpers.java:1697-1712`, `MobileBrowseActivity.java:2742-2747` |
| **P3** | **`ShelfTail` stops early on unproductive rounds or consecutive empty pages** — `MAX_EMPTY_PAGES = 10`, `MIN_ROUND_CARDS = 12`, `MAX_ROUNDS = 20`. | `ShelfTail.java:36-41` |

---

## End-to-End Home Feed Execution Trace

```text
MobileBrowseActivity.onCreate() / onSectionFocused(TYPE_HOME)
  └─ paintCachedSnapshot(TYPE_HOME)          [FeedCache.getOrRestore(sectionId)]
  └─ BrowsePresenter.onSectionFocused(TYPE_HOME)
       └─ updateSection(TYPE_HOME)           [skips refetch if SECTION_FRESH_MS = 5m]
            └─ updateVideoRows(section, mRowMapping.get(TYPE_HOME), authCheck=false)
                 └─ walkRows()               [HomeSectionPacer, INITIAL_PAGES = 2]
                      └─ YouTubeContentService.getHomeObserve()
                           ├─ checkSigned()  → YouTubeSignInService.checkAuth()
                           └─ BrowseService2.getHome()
                                ├─ signed out → AnonymousHome.resolve(probe, 4 topic feeds)
                                └─ signed in  → getBrowseRowsTV(BrowseApiHelper::getHomeQuery, TYPE_HOME)
                                                  └─ POST https://www.youtube.com/youtubei/v1/browse
                                                       ├─ RetrofitOkHttpHelper interceptor (auth + visitor)
                                                       └─ BrowseResultTV → getShelves() → ShelfSectionMediaGroup
                      └─ continueSectionListTV(nextKey, TYPE_HOME)  [paced by HomeSectionPacer]
                 └─ filterHomeIfNeeded(mediaGroups)
                 └─ VideoGroup.from(mediaGroup, section)
                 └─ MobileBrowseActivity.updateSection(videoGroup)
                      ├─ visibleFeedItems() / appendNew()
                      ├─ FeedCache.put(TYPE_HOME, mCurrentVideos)
                      ├─ VideoCardAdapter.submitList(...)
                      └─ checkFeedRunway() → BrowsePresenter.onScrollNearEnd() → ShelfTail
```

Note: `Home` has `isAuthOnly = false` (`BrowsePresenter.java:320`), so `updateVideoRows()` never blocks on `SignInError` when signed out.

---

## Required Diagnostic Reports

### 1. Home Request Authentication Report

- **Token lifecycle (`YouTubeSignInService.java`):**
  - Access header lifetime: `TOKEN_REFRESH_PERIOD_MS = 60 min` (`line 25`).
  - Cached in memory (`mCachedAuthorizationHeader`) and persisted in `AuthTokenCache` (`AUTH_TOKEN_CACHE`, `delim="|-|"` storing header + timestamp + refresh token).
  - `checkAuth()` calls `updateAuthHeadersIfNeeded()`, which restores persisted header if matching the current account's refresh token and `< 60 min` old, else refreshes via `AuthService.updateAccessToken(refreshToken)`.
  - Branded accounts: `syncWithRetrofit()` (`lines 320-338`) sets `Authorization` and, when present, `X-Goog-Pageid`.
  - 401 handling (`RetrofitOkHttpHelper.kt:238-259`): `retryOnceIfAuthRejected()` calls `YouTubeSignInService.refreshRejectedAuthHeader(rejected)` and replays the request once with the new header.
- **Request header injection (`RetrofitOkHttpHelper.kt:184-215`):**
  - Applies `X-Goog-Visitor-Id` from `AppService.instance().visitorData` on `/youtubei/v1/browse` when not already present.
  - Adds query param `t` (`YouTubeHelper.generateTParameter()`) and `prettyPrint=false`.
  - When `authHeaders` is non-empty and request is not in `authSkipList`, injects `authHeaders` (`Authorization`, optional `X-Goog-Pageid`) and omits `key` query param.
  - When `authHeaders` is empty (signed out), sends `key = AppConstants.API_KEY`.
- **Gap found:**
  - `YouTubeSignInService.invalidateCache()` (`lines 234-243`) does **not** clear `RetrofitOkHttpHelper.authHeaders`.
  - In `YouTubeAccountManager.onAccountChanged()` (`lines 268-275`), `mSignInService.invalidateCache()` runs before listeners, leaving stale `Authorization` and `X-Goog-Pageid` in `RetrofitOkHttpHelper.authHeaders` until `syncWithRetrofit()` is eventually called by `checkAuth()`.
- **Safe logging verification:** `proceedLoggedApiRequest()` (`RetrofitOkHttpHelper.kt:276-318`) logs `auth=y|n` and `visitor=<fingerprint>` only — never OAuth tokens, cookies, or account names.

### 2. InnerTube Client-Context Report

- **Endpoint:** `POST https://www.youtube.com/youtubei/v1/browse` (`BrowseApi.kt:38-44`)
- **Home Browse ID:** `"default"` (`BrowseApiHelper.kt:16`, `HOME_TV = "\"browseId\":\"default\""`)
- **Client:** `AppClient.TV` (or `AppClient.TV_LEGACY` when `MediaServiceData.isLegacyUIEnabled()` is `true`; `MediaGroupOptions.kt:14`).
  - `clientName`: `"TVHTML5"` (`Constants.kt:129`)
  - `clientVersion`: `"7.20260707.07.00"` (`Constants.kt:130`)
  - `clientScreen`: `"WATCH"` (`AppClient.kt:33`)
  - `innerTubeName`: `"7"` (`Constants.kt:187`)
  - `userAgent`: `DefaultHeaders.USER_AGENT_COBALT_CURRENT` (`Cobalt/25.lts.30.1034943-gold`, `Constants.kt:131`)
  - `Referer`: `"https://www.youtube.com/tv"` (`BrowseApi.kt:41`)
  - `tvAppInfo`: `{"appQuality":"TV_APP_QUALITY_FULL_ANIMATION","zylonLeftNav":true}` (or `LIMITED_ANIMATION` for `TV_LEGACY`) (`AppClient.kt:15-18`)
  - `visitorData`: injected into JSON body `context.client.visitorData` (`PostDataHelper.java:67`) **and** header `X-Goog-Visitor-Id` (`RetrofitOkHttpHelper.kt:190`).
  - `safetyMode`: `enableSafetyMode=false`, `lockedSafetyMode=false`, `racyCheckOk=true`, `contentCheckOk=true` (`AppClient.kt:10-12`).
- **Signed-in vs Signed-out:**
  - **Signed in:** `BrowseService2.getHome()` (`line 52`) calls `getBrowseRowsTV(BrowseApiHelper::getHomeQuery, MediaGroup.TYPE_HOME)`.
  - **Signed out:** `AnonymousHome.resolve(...)` (`lines 41-49`) probes `browseId="default"`; if empty (no visitor watch history), caches an empty verdict for `30 min` (`VERDICT_TTL_MS`) and fetches 4 topic feeds in parallel (`FEtopics_music`, `FEtopics_gaming`, `FEtopics_news`, `FEtopics_sports`) with `continuationToken = null`.

### 3. Renderer Distribution Report (Static Support vs Unparsed Gaps)

- **Top-level TV browse container (`BrowseResultTV`):**
  - `contents.tvBrowseRenderer.content.tvSurfaceContentRenderer.content.sectionListRenderer.contents`
  - **Parsed:** `shelfRenderer` only (`BrowseHelper.kt:236` `.filter { it?.shelfRenderer != null }`).
  - **Silently dropped before parsing:** `promoShelfRenderer`, `richSectionRenderer`, `itemSectionRenderer`, `gridRenderer`, standalone `videoRenderer`/`playlistRenderer`/`lockupViewModel`.
- **Inside `ShelfRenderer.content` (`WatchNextItems.kt:27-35`):**
  - **Parsed:** `horizontalListRenderer.items`, `expandedShelfContentsRenderer.items`, `gridRenderer.items`.
  - **Not modeled:** nested `shelfRenderer`, `richGridRenderer`, other TV containers.
- **Inside `ItemWrapper` (`CommonItems.kt:219-242`):**
  - **Supported:** `tileRenderer`, `gridVideoRenderer`, `videoRenderer`, `pivotVideoRenderer`, `reelItemRenderer`, `compactVideoRenderer`, `tvMusicVideoRenderer`, `gridRadioRenderer`, `pivotRadioRenderer`, `compactRadioRenderer`, `gridChannelRenderer`, `pivotChannelRenderer`, `compactChannelRenderer`, `gridPlaylistRenderer`, `pivotPlaylistRenderer`, `compactPlaylistRenderer`, `playlistRenderer`, `playlistVideoRenderer`, `musicTwoRowItemRenderer`, `continuationItemRenderer`, `shortsLockupViewModel`, `lockupViewModel`.
  - **`LockupItem` caveats (`CommonHelper.kt:252-275`):** Extracts `title`, `subtitle` (flattened metadata parts), `videoId`, `playlistId`, `channelId`, `thumbnail`, `badgeText`, `isLive`, `percentWatched`, `isShorts`. Does **not** separately populate `userName`, `publishedTime`, `viewCountText`, or `isUpcoming`.
- **Live renderer distribution counts:** **Blocked** — requires live redacted `/browse` capture from an attached signed-in device.

### 4. Raw vs Parsed Recommendation Counts

- **Status:** **Blocked** — no attached emulator or signed-in session to capture redacted raw `/browse` JSON.
- **Exact drop pipeline to instrument on device:**
  1. Raw `sectionListRenderer.contents.size` (before `.filter { it?.shelfRenderer != null }`)
  2. Kept `shelfRenderer` count
  3. Raw `ItemWrapper` count per shelf
  4. Post-`BaseMediaGroup` count (after `isEmpty`, `removeShorts`, `removeLive`, `removeUpcoming`, `removeWatched`, `legacyFilter`)
  5. Post-`BrowsePresenter.filterHomeIfNeeded()` shelf count
  6. Post-`MobileBrowseActivity.visibleFeedItems()` & `appendNew()` count (after `ShortsFilter`, channel filter, search-query tile filter, `HashSet<Video>` dedup)
  7. Final `VideoCardAdapter.getItemCount()`

### 5. Filtering Loss Report

1. **Service layer — `BaseMediaGroup.kt:11-22`:**
   - `it.isEmpty()` → drops `LockupItem` with `percentWatched == 100 && badgeText == null`.
   - `options.removeShorts` (only if `CONTENT_SHORTS_HOME` is set in `MediaServiceData`; default `MediaServiceData.java:313` hides `CONTENT_SHORTS_SUBSCRIPTIONS | CONTENT_SHORTS_HISTORY | CONTENT_UPCOMING_HOME`, **not** `CONTENT_SHORTS_HOME`).
   - `options.removeUpcoming` → **enabled by default on Home** (`CONTENT_UPCOMING_HOME`).
   - `options.removeWatched` → drops `percentWatched > 80 && !isLive()` when enabled.
   - `legacyFilter` → when `options.removeShorts` is true, invokes `YouTubeHelper.isShorts(it, options.enableLegacyUI)` which checks thumbnail URL markers and (in legacy UI) drops videos `<= SHORTS_LEN_MS`.
2. **Presenter layer — `BrowsePresenter.java:1615-1632`:**
   - `filterHomeIfNeeded()` removes any Home shelf matching substrings `"Primetime"`, `"News"`, `"news"`, `"NBA TV"`, `"The Life of a Showgirl"`, `"FIFA World Cup"`, or exact `breaking_news_row_name` / `covid_news_row_name`.
3. **Mobile UI layer — `MobileBrowseActivity.java:2770-2785`:**
   - `!ShortsFilter.isShort(video)` — always drops `video.isShorts` on phone (no toggle).
   - `(!video.isChannel() || video.isPlaylistAsChannel())` — drops channel cards.
   - `!isSearchQueryTile(video)` — drops search-suggestion tiles with no video/playlist/channel ID.
   - `appendNew()` (`lines 2738-2747`) — deduplicates via `HashSet<Video>` using `Video.equals()`.

### 6. Continuation Success Report

- **Page-level (section list) continuations:**
  - Initial `BrowseResultTV.getContinuationToken()` (`BrowseHelper.kt:269-273`): checks `tabs`, `twoColumnRenderer`, `sectionListRenderer.continuations`, first shelf token, `gridRenderer`.
  - Subsequent `SectionListContinuation.getContinuationToken()` (`WatchNextHelper.kt:79-80`): checks `continuations`, else falls back to `getShelves()?.firstOrNull()?.getContinuationToken()`. Does **not** parse `continuationItemRenderer`.
  - Paced by `HomeSectionPacer` (`INITIAL_PAGES = 2`, pauses while view is not resumed, wakes on `demand()` from `checkFeedRunway()` / `onScrollNearEnd()`).
- **Shelf-level continuations:**
  - After the section list walk finishes, `ShelfTail` rotates through all shelves that have `nextPageKey != null` (round-robin, one in flight at a time).
  - `Shelf.getContinuationToken()` (`BrowseHelper.kt:299-301`) reads `shelfRenderer.content.horizontalListRenderer.continuations` and `gridRenderer.continuations`, but not `expandedShelfContentsRenderer` continuations.
  - When every shelf is spent, `ShelfTail.startRound()` re-fetches Home and appends new cards (`MAX_ROUNDS = 20`, stops if `< 12` net new cards or `10` consecutive empty pages).
- **Signed-out fallback caveat:** `AnonymousHome.mergeTopicFeeds()` returns `Pair(rows, null)` (`BrowseService2.kt:552`), so signed-out topic fallback has **no** page-level continuation (only shelf-level via `ShelfTail`).

### 7. Home UI Rendering Report

- **Account switching & cache:**
  - `AccountsSheet.java:78-89` calls `AccountSelectionPresenter.selectAccount(account)` (or `null` for signed-out).
  - `MobileMainApplication.java:935` registers `MediaServiceManager.instance().addAccountListener(account -> FeedCache.clear())` (clears memory + disk snapshots).
  - `BrowsePresenter.onAccountChanged()` (`lines 1711-1731`) clears `mSectionFetchTimeMs`, `mShelfTails`, drops boot prefetch, disposes active actions (when `sSkipRedundantRefocusLoad` is true), and calls `updateSections()`.
  - **Gap:** `FeedCache.clear()` deletes snapshot files asynchronously on a daemon thread (`FeedSnapshotCleaner`), and `YouTubeSignInService.invalidateCache()` does not immediately clear `RetrofitOkHttpHelper.authHeaders`.
- **Card binding (`VideoCardAdapter.java:68-82`):**
  - `areItemsTheSame`: `oldItem.equals(newItem)` (ID-based via `hashCodeAny`).
  - `areContentsTheSame`: `oldItem == newItem` (reference equality).
  - `ACTION_SYNC` (DeArrow/progress) forces partial rebind via `notifyItemChanged(i, PAYLOAD_SYNC)`.
- **Stale-while-revalidate (`MobileBrowseActivity.java:1605-1645, 2464-2510`):**
  - Last-session disk snapshots are held in `mLastSessionFallback` behind the loading skeleton and only shown if the first load fails.
  - In-memory snapshots stay on screen while `mAwaitingFreshContent = true` and swap out atomically when the first fresh page lands.

---

## Live Device Capture — Signed-In (`c80dc65c`, `24069PC21I`, 2026-12-30)

Captured on updated `io.github.aleixrodriala.arc.debug` (arm64-v8a) over Wi-Fi (`protocol=h2`, `tls=TLSv1.3`, `encoding=br`, `auth=y`, `visitor=692cc34695`):

| Request | `rawSections` | `keptShelves` | `droppedNonShelf` | `parsedItems` | `shelvesWithCont` | `pageCont` |
|---|---:|---:|---:|---:|---:|---|
| Initial (`aid=2`, 1303 ms) | 3 | 3 | 0 | 16 | 3 | `y` |
| Continuation p2 (`aid=3`, 259 ms) | 4 | 4 | 0 | 22 | 4 | `y` |
| Continuation p3 (`aid=4`, 291 ms) | 4 | 4 | 0 | 20 | 4 | `y` |
| **Total (p1–p3)** | **11** | **11** | **0** | **58** | **11** | **`y` (paused at p4)** |

- **Exact `feed-drops` accounting (`57` items delivered to `MobileBrowseActivity`):**
  - `kept`: **41** personalized Home cards rendered (`feed-grid size=41`).
  - `dup`: **4** (1 repeated video per shelf across 4 shelves).
  - `channel`: **12** (two shelves of channel-shaped items on p2: `7 + 5`, intentionally filtered by `MobileBrowseActivity`).
  - `short`: **0**, `query`: **0**.
- **Pagination:** Paused cleanly at `home-walk wait page=4 reason=no-demand` until scrolled.
- **Cold-start double fetch:** Did **not** reproduce on this signed-in launch.

## Live Device Capture — Signed-Out (`c80dc65c`, `24069PC21I`, 2026-12-30)

Captured on `io.github.aleixrodriala.arc.debug` (arm64-v8a) over Wi-Fi (`protocol=h2`, `tls=TLSv1.3`, `encoding=br`):

| Request | `rawSections` | `keptShelves` | `droppedNonShelf` | `parsedItems` | `shelvesWithCont` | `pageCont` |
|---|---:|---:|---:|---:|---:|---|
| Home probe (`default`, `auth=n`) | 2 | 1 | 1 | 0 | 0 | `n` |
| Topic feed 1 (`aid=2`, 511 ms) | 4 | 4 | 0 | 24 | 4 | `y` |
| Topic feed 2 (`aid=3`, 293 ms) | 5 | 5 | 0 | 21 | 4 | `y` |
| Topic feed 3 (`aid=4`, 453 ms) | 4 | 4 | 0 | 20 | 4 | `y` |
| Topic feed 4 (`aid=5`, 363 ms) | 3 | 3 | 0 | 38 | 0 | `n` |
| **Total topic fallback** | **16** | **16** | **0** | **103** | **12** | dropped by `AnonymousHome` |

- **Final `feed-grid` size:** **67** cards (12 duplicate items dropped in one row, 2 empty rows, plus filtered shelves/items) with `shelf-tail ready section=0 shelves=8`.
- **Signed-in capture:** Pending user sign-in on `c80dc65c`.

## Applied P0 Fixes & Regression Tests (2026-12-30)

The two confirmed **P0** account-switch cache leaks were fixed in `MediaServiceCore` and verified with unit tests:

1. **`YouTubeSignInService.invalidateCache()`** (`MediaServiceCore/youtubeapi/src/main/java/com/liskovsoft/youtubeapi/service/YouTubeSignInService.java:232-246`): Immediately calls `RetrofitOkHttpHelper.getAuthHeaders().clear()` so no request fired before the next `checkAuth()` → `syncWithRetrofit()` can send the previous account's `Authorization` or `X-Goog-Pageid`.
2. **`AppServiceIntCached.invalidateCache()`** (`MediaServiceCore/youtubeapi/src/main/java/com/liskovsoft/youtubeapi/app/AppServiceIntCached.java:261-271`): Synchronizes on `mAppInfoSync`, clears `mAppInfo = null`, and clears persisted `AppInfoCached` via `getData().setAppInfo(null)` (when non-null) so `getAppInfoSync()` cannot re-adopt the previous account's `visitorData` when `sPersistedAppInfoEnabled` is enabled.

**Unit test verification (`:youtubeapi:testDebugUnitTest` → `BUILD SUCCESSFUL`):**
- `com.liskovsoft.youtubeapi.service.AccountSwitchCacheTest` — `invalidateCacheClearsRetrofitAuthHeaders` **PASSED** (Robolectric).
- `com.liskovsoft.youtubeapi.browse.v2.BrowseResultTVFixtureTest` — **2/2 PASSED** using redacted synthetic `BrowseResultTV` JSON fixtures (baseline shelf filtering + continuation token extraction).

*Note:* The P1/P2 parser/filtering changes below remain **not applied** pending live redacted `/browse` captures from an attached signed-in device/emulator.

## Proposed Further Changes (Pending Live Capture)

1. **`YouTubeSignInService.invalidateCache()` (`MediaServiceCore`):** Immediately clear `RetrofitOkHttpHelper.getAuthHeaders().clear()` so no post-switch request can carry the previous account's `Authorization` or `X-Goog-Pageid`.
2. **`AppServiceIntCached.invalidateCache()` (`MediaServiceCore`):** Clear persisted `AppInfoCached` (or mark `visitorData` stale on account change) so switching accounts does not reload the previous account's `visitorData`.
3. **Diagnostic instrumentation (debug-only, no credentials/cookies):** Log one `NetPath` line per `/browse` response with:
   - `rawShelves`, `keptShelves`, `droppedByType`, `rawItems`, `parsedItems`, `filteredBaseMediaGroup`, `filteredHomeTitles`, `filteredMobileUi`, `hasPageContinuation`, `shelvesWithContinuation`.
4. **Parser coverage (confirm against live redacted fixture first):**
   - Inspect live signed-in `browseId="default"` response before widening `BrowseResultTV.getShelves()` or `SectionListContinuation`.
   - Do **not** blindly remove `ShortsFilter` or `filterHomeIfNeeded()` preferences without confirming how many legitimate recommendation shelves they drop.
5. **Unit tests (to add with redacted fixtures):**
   - `YouTubeSignInService` account-switch clears `RetrofitOkHttpHelper.authHeaders`.
   - `BrowseResultTV` fixture test asserting shelf/item counts and continuation token extraction.
   - `BrowsePresenter.filterHomeIfNeeded()` & `MobileBrowseActivity.visibleFeedItems()` loss-accounting tests.

---

## Next Steps to Complete Live Verification

1. Attach an Android emulator or device (`adb devices -l`) and sign in to a test Google account in ViewTube debug build (`.\gradlew.bat :smarttubetv:assembleStmobileDebug -PemulatorAbi`).
2. Capture redacted `/browse` counts (no `Authorization`, `Cookie`, `SAPISID`, or email/name) for:
   - Signed-in Home initial load + pages 2–3
   - Signed-out Home initial load
   - Account A → Signed-out → Account B switch
3. Update sections 3, 4, and before/after counts in this document with the measured fixture data, then implement only the confirmed minimal fixes and regression tests.
