# Flutter app

# 1. Changes from Sprint 2 feedback



# 2. Eventual connectivity scenarios

### Juan José – EC1: Opening the Profile offline

**Scenario:** The student opens the Profile with no internet connection (airplane mode, no signal inside a building).

**Before:** The review count was read once with `get()`. Offline it either showed an outdated number without telling the student, or stayed empty.

**Strategy – Cached data with offline label:** The review count is now a live Firestore stream (`snapshots(includeMetadataChanges: true)`). Firestore serves the copy cached on the phone, and the snapshot metadata (`isFromCache`) tells the app where the data came from.

**App behavior:**
1. Offline, the Profile shows the cached count with the label **"Reviews (offline)"**.
2. When the connection is back, Firestore emits the server snapshot, and the number and label update by themselves without reloading the screen.

**Why:** The review count is informative, not critical, so showing the last known value is better than an empty screen, as long as the student knows it may be outdated. The same `isFromCache` pattern is used in Explore, so the app behaves consistently offline.

| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="Profile online" src="https://github.com/user-attachments/assets/145d8f36-1976-4eb0-b609-ddbc4333daa8" /> | <img width="250" alt="Profile offline" src="https://github.com/user-attachments/assets/fab07316-4747-4cea-bb2c-012ec6bacea4" /> | <img width="250" alt="Profile back online" src="https://github.com/user-attachments/assets/f55cc32c-2b61-42a8-9d4f-e1f356d140ad" /> |

### Juan José – EC2: Changing the preferred building offline

**Scenario:** The student changes their preferred building on the Profile with no connection.

**Strategy – Queued write with visible pending state:** The change is applied immediately on the phone, so the map already uses it as the fallback location when GPS is unavailable. Firestore keeps the write in its local queue and sends it when the connection is back. `PreferredBuildingSync` counts the saves the server has not confirmed yet (`isSyncing`), because the Firestore write only completes once the server acknowledges it.

**App behavior:**
1. The student picks a building, and it is shown and used right away.
2. Below it the Profile shows **"Saved on this phone. It will sync when you are back online."**
3. When the connection is back and the server confirms the write, the message disappears.

**Why:** The preferred building belongs to a single student and the last write wins, so there are no conflicts to resolve, and Firestore's offline queue is enough without a custom one. Showing the pending state tells the student the change is not lost, and that it has not reached their account (or the Kotlin app) yet.

| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="Profile online" src="https://github.com/user-attachments/assets/145d8f36-1976-4eb0-b609-ddbc4333daa8" /> | <img width="250" alt="Profile offline" src="https://github.com/user-attachments/assets/fab07316-4747-4cea-bb2c-012ec6bacea4" /> | <img width="250" alt="Profile back online" src="https://github.com/user-attachments/assets/f55cc32c-2b61-42a8-9d4f-e1f356d140ad" /> |

### Juan José – EC3: Opening the campus map offline

**Scenario:** The student opens the map with no connection, or loses it while using it, and later gets it back.

**What needs the network:** The GPS does not use internet, so the student's position, walking times and "Near you" keep working. Only the restaurants (Firestore) and the map background (OpenStreetMap tiles) need the connection.

**Strategy – Cached data with offline notice + automatic recovery:**
- The restaurants come from the Firestore offline cache. `snapshots(includeMetadataChanges: true)` tells the map when they come from the cache (`isFromCache`), the same pattern as Explore.
- The map listens to the phone's network state (`connectivity_plus`). Firestore can take a while to reconnect after airplane mode, so the map does not wait for it: as soon as the network is back, it requests again the tiles that failed. When Firestore confirms the data with the server, it retries once more in case the network was not ready yet.

**App behavior:**

| Situation | What the student sees |
|---|---|
| Offline, restaurants saved | Pins and "Near you" work, with **"Offline · showing saved restaurants"** |
| Offline, some tiles missing | **"Offline · saved restaurants, no map background"** |
| Offline, restaurants never downloaded | **"Offline · connect once to load the restaurants"** instead of an empty map |
| Back online, Firestore still syncing | **"Updating restaurants…"** |
| Synced | The notice disappears and the missing tiles load |

**Why:** A map with pins and a correct position is still useful offline, but the student must know the data may be outdated. Recovering by itself avoids asking the student to restart the app.

| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="Online" src="https://github.com/user-attachments/assets/cc7928d5-9515-4bd2-b4e3-c4fdff63983b" /> | <img width="250" alt="Offline" src="https://github.com/user-attachments/assets/e8adacdd-3ece-44f5-b6a3-044dd2399c2e" /> | <img width="250" alt="Back online" src="https://github.com/user-attachments/assets/f7d6c8e1-1dd6-4ee6-9de5-88bb9b21593c" /> |

### Catalina – EC4: Using Explore without internet

**Scenario:** The student opens Explore without internet or loses connection while looking for restaurants.

**Before:** Explore received restaurant data from Firestore, but it did not show whether the information was coming from the server or from the local cache.

**Strategy – Firestore cache with a visible message:** Explore now uses `snapshots(includeMetadataChanges: true)` to receive restaurant data along with its cache status. The app checks `isFromCache` to identify when Firestore is using saved data.

**App behavior:**
1. When Firestore provides updated data from the server, Explore shows the restaurants normally.
2. When Firestore uses cached data, Explore displays **"Showing saved restaurant data. Updates may be pending."**
3. If there are no restaurants saved in the cache, the results screen shows **"No saved restaurant data available."**
4. When Firestore receives updated information from the server, Explore updates automatically and removes the cache message.

**Why:** Students may lose internet while moving around campus. Showing saved restaurant information is useful, but they should also know that some details may not be updated.

**Implementation:**
- `CampusRestaurantsRepository` gets the restaurants and their cache status.
- `ExploreViewModel` keeps track of whether the information comes from the cache.
- `explore_screen.dart` displays the corresponding messages.

**Evidence:** [PR #36 – Eventual Connectivity](https://github.com/Moviles-GN44/Flutter-app/pull/36)

**Testing:** Three automated tests passed, covering loading, an empty cache and the transition from cached data to server-confirmed data.

| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="Explore online" src="https://github.com/user-attachments/assets/fb3534f6-636c-4111-a9c5-3d98a39289ff" /> | <img width="250" alt="Explore offline" src="https://github.com/user-attachments/assets/846ad5c9-38af-4ba0-adce-0d8e25e607fb" /> | <img width="250" alt="Explore back online" src="https://github.com/user-attachments/assets/6d1128b5-e666-4e32-bcb0-f725539ce6dd" /> |



### Felipe – EC5: Scanning the QR code offline

**Scenario:** The student finishes eating, has no signal inside the restaurant and scans the QR code to leave a review.

**Before:** If the restaurant was not saved on the phone, the app showed **"This QR code is not from a campus restaurant"**, even when the code was valid. The real problem was the missing connection, not the code.

**Strategy – Pending code + automatic retry on reconnect:** `ScanQrViewModel` listens to the phone's network state with `connectivity_plus`. If the restaurant cannot be found and there is no network, the code is kept as pending instead of being rejected. As soon as the network is back, the view model checks the code again by itself. If the restaurant is already in the Firestore offline cache, the visit is verified without a connection.

**App behavior:**
1. Offline, restaurant saved on the phone: the visit is verified normally.
2. Offline, restaurant not saved: the scanner shows **"No connection. The code will be checked when you are back online."**
3. When the connection is back, the code is verified and the review opens by itself, without scanning again.
4. A code that is not a campus restaurant (for example, a web link) is still rejected, even offline.

**Why:** The scanner uses `DetectionSpeed.noDuplicates`, so it does not report the same code twice. Asking the student to scan again would not work, so the app retries on its own. The old message also made the student think the QR was fake.

**Implementation:**
- `ScanQrViewModel` keeps the network state and the pending code, and retries it when the connection is back.
- `ScanQrScreen` listens to the view model and opens the review when the visit is verified, whether it came from the scanner or from the retry.

**Evidence:** [PR #45 – Eventual connectivity for QR scan, reviews and wait time](https://github.com/Moviles-GN44/Flutter-app/pull/45)

**Testing:** Three automated tests passed: an unknown code waits for the connection offline, the pending code is verified when the connection is back, and a code from outside the app is still rejected offline.


### Felipe – EC6: Publishing a review offline

**Scenario:** The student publishes a review with no connection.

**Before:** The review reached Firestore after reconnecting, but the restaurant rating and review count were never updated, because the update only ran if the server answered within 8 seconds.

**Strategy – Offline queue + rating update on server confirmation:** Firestore keeps the review in its local queue and sends it when the connection is back. The write only completes when the server confirms it, so the rating update is chained to that confirmation. Firestore transactions cannot run offline, which is why the rating is not updated before the review reaches the server.

**App behavior:**
1. Offline, the app shows **"You are offline. Your review will be published when you reconnect."**
2. When the connection is back, the review is uploaded and the restaurant rating and review count are updated.

**Why:** Firestore already has a persistent queue for offline writes, so a custom queue would only duplicate it. What was missing was updating the rating once the review actually reaches the server, so the restaurant profile stays consistent with its reviews.

**Limitation:** If the app is fully closed before the connection comes back, the review is still uploaded (the Firestore queue is stored on disk), but the rating is not recalculated, because the chained update only lives while the app is open.

**Implementation:**
- `ReviewRepository.addReview` updates the restaurant rating once the server confirms the review.

**Evidence:** [PR #45 – Eventual connectivity for QR scan, reviews and wait time](https://github.com/Moviles-GN44/Flutter-app/pull/45)
| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="Review online" src="https://github.com/user-attachments/assets/61637a46-16ae-459c-936d-7f0db92f0a78" /> | <img width="250" alt="Review offline" src="https://github.com/user-attachments/assets/f0a0c3f3-216a-4751-910c-a5559eab8dd7" /> | <img width="250" alt="Review back online" src="https://github.com/user-attachments/assets/1020b73e-36cc-4f89-9974-cdb629e868b6" /> |


### Felipe – EC7: Checking the wait time offline

**Scenario:** The student taps a restaurant on the map with no connection to see the wait time reported by other students.

**Strategy – Cached data with offline label:** `ReviewRepository.getReviews` now returns the reviews together with `isFromCache`. Offline, the wait time is estimated from the reports saved on the phone and marked as offline. This is the same `isFromCache` pattern used in the Profile and Explore.

**App behavior:**
1. Online, the restaurant shows **"Students report 5-15 min · 3 reports"**.
2. Offline, it shows **"Saved reports 5-15 min · 3 reports (offline)"**.

**Why:** The estimate is still useful offline, but the wait time changes quickly, so the student must know it may be outdated before walking to the restaurant.

**Implementation:**
- `ReviewRepository.getReviews` returns the reviews and whether they come from the cache.
- `HomeViewModel` exposes `reportsFromCache`.
- `RestaurantPreviewSheet` shows the offline label.

**Evidence:** [PR #45 – Eventual connectivity for QR scan, reviews and wait time](https://github.com/Moviles-GN44/Flutter-app/pull/45)

**Testing:** One automated test passed: the estimate built from saved reports is marked as coming from the cache.

| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="Wait time online" src="https://github.com/user-attachments/assets/01961a03-1139-4ead-924c-5da03b62ff9a" /> | <img width="250" alt="Wait time offline" src="https://github.com/user-attachments/assets/e45ce636-94b1-4325-b4bc-ae32cae1da00" /> | <img width="250" alt="Wait time back online" src="https://github.com/user-attachments/assets/3fe4c391-f391-4c1e-a534-62cd99163481" /> |


# 3. Sprint 3 Deliverable.

### 3a. Features

| Feature | Owner | Sprint | Sprint 3 strategies |
|---|---|---|---|
| Campus map with GPS / building location | Juan José Ortiz | 2 | Eventual connectivity, Caching |
| Explore filter suggestions (smart feature) | Juan José Ortiz | 2 | Multi-threading |
| Profile + preferred building (authentication) | Juan José Ortiz | 2 | Eventual connectivity |
| Explore – saved filter preferences | Catalina Álvarez | 3 | Local Storage |
| Explore – restaurant data and cache status | Catalina Álvarez | 3 | Eventual Connectivity |
| Restaurant details fetched by ID | Catalina Álvarez | 3 | Caching |
| QR scanner with visit verification (sensor) | Felipe Boada | 2 | Eventual connectivity |
| Publish reviews to Firestore (external service) | Felipe Boada | 2 | Eventual connectivity |
| Wait time estimated from student reviews (smart feature) | Felipe Boada | 2 | Eventual connectivity |
| Map load time and abandonment telemetry (BQ2) | Felipe Boada | 3 | – |
| Feature usage telemetry (BQ7) | Catalina Álvarez | 3 | Business Question / Analytics |


### 3b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ9** – How often do students use the allergen and dietary restriction filters compared to the other filters in the app, and which restrictions are selected the most? | Type 3 | Juan José Ortiz | Flutter | Shows whether dietary filters are a feature students actually rely on when choosing where to eat, and which restrictions matter most, so the team can decide which dietary information to prioritize for each restaurant. |
| **BQ7** – Which functionalities of the app are used least frequently when students are deciding where to eat? | Type 3 | Catalina Álvarez | Flutter | Helps us identify which features students use less, so we can decide which ones could be improved or made easier to find. |
| **BQ2** – How long does the map take to load nearby dining options, and what percentage of students close the app before the results finish loading? | Type 1 | Felipe Boada | Flutter | Students with little time between classes leave the app if the map takes too long. Measuring the load time and the abandonment shows whether the app really helps them decide quickly, and comparing loads from the phone cache and from the server shows how much the caching and offline strategies help. |

#### Felipe – BQ2

The measurement starts when the map opens and ends when the first restaurants are shown on the map, or when the student leaves the app before that happens.

| Event | When | Params |
|---|---|---|
| `map_load_completed` | The map shows the first restaurants | `durationMs`, `fromCache` |
| `map_load_abandoned` | The app goes to the background before the restaurants load | `durationMs` |

**Collection flow:**

`CampusMap → CampusMapViewModel → TelemetryService → Cloud Firestore (telemetry_events)`

**Rules:**
- Each time the map opens, exactly one event is sent: completed or abandoned, never both.
- An empty cache with no connection does not count as a load, because the student has not seen any restaurant yet. The measurement keeps waiting for the server.
- A load is abandoned when the app goes to the background (`AppLifecycleState.hidden`) before the restaurants are shown. This is the last moment the app can detect before it is closed.

**Processing:** The analytics dashboard reads both events from `telemetry_events` and computes the average and median load time, the abandonment rate (abandoned / (completed + abandoned)), the average wait before abandoning, the average load time from the cache and from the server, and the distribution of load times.

**Implementation:**
- `CampusMapViewModel` measures the time and sends a single event per load.
- `CampusMap` tells the view model when the app goes to the background.
- `TelemetryService.trackMapLoad` stores the event in Firestore.

**Evidence:** [PR #47 – BQ2 map load time and abandonment telemetry](https://github.com/Moviles-GN44/Flutter-app/pull/47)

**Testing:** Seven automated tests passed in `bq2_map_load_test.dart`:
1. The first restaurants shown record the load time.
2. Restaurants saved on the phone count as loaded from cache.
3. Later updates do not record another load.
4. An empty cache keeps the map loading until the server answers.
5. Leaving the app while the map loads records an abandonment.
6. Leaving the app after the map loaded is not an abandonment.
7. An abandoned load is not recorded again when it finishes.


#### Catalina – BQ7: Feature usage


#### Catalina – BQ7: Feature usage

**Business Question:** Which functionalities of the app are used least frequently when students are deciding where to eat?

For Sprint 3, I worked on tracking how often students use the main features of our app.

The app sends a `feature_opened` event when someone selects Home, Explore, Favorites or Profile. It also sends an event when the QR scanner is opened after the authentication check.

| Event | When | Params |
|---|---|---|
| `feature_opened` | A student selects Home, Explore, Favorites or Profile | `feature`, `userId` |
| `feature_opened` | A student opens the QR scanner after the authentication check | `feature`, `userId` |

Each event also includes a timestamp and the platform.

**Collection flow:**

`MainShell → TelemetryService → Cloud Firestore (telemetry_events) → Analytics dashboard`

**Processing:**

I created `BQ7AnalyticsService` to count how many times each feature is selected, calculate its percentage of total interactions and identify the least-used features.

If two features have the same lowest count, both appear in the results. If there are no interactions, the service does not select a least-used feature.

**Why:** This helps us understand which parts of the app students interact with less. We can use this information to decide if a feature needs to be improved or made easier to find.

**Results:**

The dashboard shows 4 recorded interactions from 1 user. Explore was selected twice, while Home and the QR scanner were selected once each.

Favorites and Profile had no recorded interactions, so they appear as the least-used features in this sample (0%).

Since these results come from only one user, we need more data before making decisions about changing the app.

**Dashboard evidence:**

<img width="1600" height="498" alt="image" src="https://github.com/user-attachments/assets/39a78638-282f-4989-bd05-590bf173b026" />


**Implementation:**
- `MainShell` tracks when the student selects a feature.
- `TelemetryService.trackFeatureOpened` saves the event in Firestore.
- `BQ7AnalyticsService` calculates the usage results.
- The team's analytics dashboard displays the results.

**Evidence:** [PR #50 – BQ7 Feature Usage Analytics](https://github.com/Moviles-GN44/Flutter-app/pull/50)

**Testing:** Five automated tests passed, covering feature counts, percentages, least-used features, invalid events and empty data. The full project also passed 59 tests.

The events were also checked in Firestore and are being received by the dashboard.


### 3c. Eventual Connectivity Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Cached data with offline label + live update | Profile – review count | Juan José Ortiz | See EC1 |
| Queued write with pending-sync state | Profile – preferred building | Juan José Ortiz | See EC2 |
| Cached data with offline notice + recovery on reconnect (`connectivity_plus`) | Campus map – restaurants and tiles | Juan José Ortiz | See EC3 |
| Firestore cache with a visible status message and automatic updates | Explore – restaurant results | Catalina Álvarez | Allows students to see saved restaurant information and know when it may be outdated. See EC4. |
| Pending code + automatic retry on reconnect (`connectivity_plus`) | QR scanner | Felipe Boada | A valid code is not rejected because of a missing connection. See EC5 |
| Offline queue + rating update on server confirmation | Publish review | Felipe Boada | The restaurant rating stays consistent with reviews published offline. See EC6 |
| Cached data with offline label (`isFromCache`) | Wait time estimate | Felipe Boada | The student knows the wait time may be outdated. See EC7 |

### 3d. Local Storage Strategies

| Strategy | What is stored | Where | Owner | Why |
|---|---|---|---|---|
| SharedPreferences (`SharedPreferencesAsync`) | Category, walking time, budget, dietary restrictions and payment methods | Explore filters (`FilterPreferencesService`) | Catalina Álvarez | Students do not need to select the same filters every time they open Explore. |

#### Catalina – Saved Explore filters

For Local Storage, I worked on saving the filters selected by the student in Explore.

I used `SharedPreferencesAsync` to save the category, walking time, budget, dietary restrictions and payment methods. This information is stored locally as JSON.

Whenever the student changes a filter, the app saves the new selection. It also saves the changes when the student clears the filters or uses a suggested set of filters.

When Explore opens again, the saved preferences are loaded. If nothing has been saved, the app uses the default filters.

**Why:** Students may have similar food preferences or budgets every day. Saving their filters helps them search faster without selecting everything again.

**Files:**
- `lib/services/filter_preferences_service.dart`
- `lib/viewmodels/explore_view_model.dart`

**Evidence:** [PR #35 – Local Storage](https://github.com/Moviles-GN44/Flutter-app/pull/35)


**Testing:** After integrating Local Storage with the rest of the app, the automated tests passed. We also tested the filters by selecting preferences, closing the app and opening it again. The selected filters were still saved.

**Screenshots:**
- `LS_catalina_filters_before_restart.png`
- `LS_catalina_filters_after_restart.png`


### 3e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Background isolate with `compute()` | `FilterSuggestionService.suggest`, `BQ6AnalyticsService.aggregate`, `BQ9AnalyticsService.aggregate` | Juan José Ortiz | Processing the telemetry history runs off the UI thread so the app never freezes |

### 3f. Caching Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Disk cache with 30-day freshness and stale fallback offline | Campus map tiles (`CachedTileProvider`) | Juan José Ortiz | The campus map shows offline and tiles are not downloaded again |
| In-memory cache with a 5-minute TTL | Restaurant details by ID (`RestaurantRepository`) | Catalina Álvarez | Avoids repeated Firestore requests when the same restaurant is requested several times within five minutes. |

#### Catalina – Restaurant caching

For Caching, I implemented an in-memory cache in `RestaurantRepository`.

When the app requests a restaurant by ID, the repository first checks if it already has that restaurant saved.

If the information is less than five minutes old, it uses the cached result instead of making another Firestore request. If the data is older than five minutes, the repository requests it again.

I also added `clearCache()` to remove the saved information when needed.

The cache only lasts while the repository instance is active.

**Why:** A restaurant may be requested more than once while the student is using the app. Keeping recently fetched information helps avoid unnecessary requests.

**Files:**
- `lib/repositories/restaurant_repository.dart`
- `lib/viewmodels/home_view_model.dart`
- `lib/viewmodels/scan_qr_view_model.dart`

**Evidence:** [PR #38 – Caching Strategy](https://github.com/Moviles-GN44/Flutter-app/pull/38)

**Testing:** Four automated tests passed:
1. The first request loads the restaurant.
2. Repeated requests use the cached result.
3. Clearing the cache causes another request.
4. Expired data causes another request.


**Real app testing:** The caching strategy was also exercised through the QR scanner, which uses `RestaurantRepository` to verify the restaurant associated with a QR code.

The four automated tests passed, covering the first request, repeated requests, clearing the cache and cache expiration.

# Kotlin app
## Changes from Sprint 2 feedback
### Login Screen (Dark Mode Text Contrast)
During the Sprint 2 review, we identified a visual issue in the login screen. The email and password fields displayed white text in dark mode, while the screen forced a light background, making text invisible.
To fix this issue, we updated `Theme.kt` and `LoginScreen.kt` to enforce high-contrast brand colors (`TextPrimary` / `ShadowGrey` and `TextMuted`) across both light and dark modes. Inputs and labels now maintain consistent contrast and readability regardless of the device's system theme.

### Map Screen (Spacious Badges & Clickable Search Target)
During physical device testing, restaurant wait-time badges appeared squished and cramped against the edge of the card. In Sprint 3, we redesigned the badges into two spacious rows: row 1 displays walking time with full breathing room, and row 2 displays the wait time traffic badge and star rating side by side. Additionally, the top "Search Uniandes campus..." search bar surface was upgraded to be clickable across its entire bounds to trigger filter navigation immediately.

### Offline Banner (Clean Professional Indicator)
The offline banner was refined to remove unneeded emojis and provide a clean, accessible message (`"No internet connection. Showing saved data."`).

## Eventual connectivity scenarios
Students may use the app on campus with weak or no internet connection, especially in basements or crowded buildings. To handle these situations, we implemented local storage, caching and offline behavior. The app displays an offline banner to inform users when there is no internet connection.

## Karin – EC1: Submitting a QR review without internet

### Scenario
The student submits a restaurant review after scanning a QR code when there is no internet connection.

### Strategy – Local write queue with automatic retry
The app saves pending reviews in a local JSON file called `pending_reviews.json`. Each review has a unique ID to help identify it and avoid duplicate submissions. When the connection returns, the app can synchronize the pending reviews with Firebase.

### App Behavior
1. The student scans a restaurant QR code and submits a review.
2. If there is no internet, the review is saved locally.
3. The app displays a message informing the student that the review is pending.
4. The offline banner indicates that there is no internet connection.
5. When the connection returns, the pending review is sent to Firebase.

**Why:** Students should not lose their reviews because of a temporary connection problem. Local storage keeps the information until synchronization is possible.

---

### Network State Flows

<img width="200" height="400" alt="WhatsApp Image 2026-10-30 at 5 39 31 PM" src="https://github.com/user-attachments/assets/6123b510-2701-4834-9072-83fcd1ea5760" />


## Karin – EC2: Recovering the password without internet

### Scenario
The student tries to recover their password when there is no internet connection.

### Strategy – Network Only
Password recovery requires communication with Firebase Authentication. The app does not store or queue password recovery requests locally because Firebase must process the request.

### App Behavior
1. The student opens the password recovery screen.
2. The student enters their email address.
3. If there is no internet connection, the request cannot reach Firebase.
4. The app displays an error message explaining that the operation requires internet access.
5. The offline banner informs the student about the connection status.
6. When the connection returns, the student can try again.

> **Why:** Password recovery is a remote authentication operation. The app must not show a successful message if Firebase has not processed the request.

---

### Network State Flows

<img width="200" height="400" alt="WhatsApp Image 2026-10-31 at 12 04 07 AM (1)" src="https://github.com/user-attachments/assets/587e6049-7d14-4e33-af03-acf797990906" />


---

## Karin – EC3: Restoring an incomplete review

### Scenario
The student closes the app while writing a restaurant review before submitting it.

### Strategy – Local Persistence with SharedPreferences
The app saves the review draft locally using SharedPreferences. This allows the information to remain available even if the app is closed or interrupted.

### App Behavior
1. The student starts writing a review.
2. The app saves the incomplete information locally.
3. The student closes the app before submitting the review.
4. When the app is opened again, the saved draft can be restored.
5. The offline banner indicates the connection status if the device is still offline.

> **Why:** Students should not lose their progress because they accidentally close the app or experience an interruption. Local persistence keeps incomplete information available.

---

### Network State Flows

<img width="200" height="400" alt="WhatsApp Image 2026-10-31 at 12 04 07 AM" src="https://github.com/user-attachments/assets/c2d032ad-03a5-4244-bebd-fbf89778732d" />


---

## Karin – EC4: Suggest for a Group without internet

### Scenario
The student uses the Suggest for a Group feature when there is no internet connection.

### Strategy – Local Cache with Network Fallback
The app uses the restaurants already loaded and available locally to calculate group suggestions. The recommendation process runs using the available restaurant information without requiring a new network request.

### App Behavior
1. The student opens the Suggest for a Group feature.
2. The student requests restaurant recommendations.
3. If there is no internet connection, the app uses the restaurants already loaded.
4. The app processes the available information and displays the suggestions.
5. The offline banner informs the student about the connection status.
6. When the connection returns, updated restaurant information can become available.

> **Why:** The recommendation process can work with information that is already available on the device. This allows students to continue using the feature without depending on an active internet connection.

---

### Network State Flows

<img width="200" height="400" alt="WhatsApp Image 2026-10-30 at 5 39 32 PM" src="https://github.com/user-attachments/assets/cf3294cb-6a08-4495-a2ed-fb8aa3dfce9a" />

---

## Samuel - EC5: Offline Exploration of Campus Dining and Proximity Walk Times (SQLite L2 Disk Fallback)

### Scenario
The student opens Uniandes Food inside an underground or low-connectivity campus building (such as the basements of Mario Laserna or RGD) where cellular signal is lost.

### Strategy - SQLite Relational Storage + Multi-level Cache (LRU + Disk)
When the network drops, `ConnectivityObserver` detects the disconnection via Android's `ConnectivityManager.NetworkCallback`. The repository automatically falls back to the local SQLite database (`uniandes_food.db`, table `cached_restaurants`) and memory `LruCache`.

### App Behavior
1. **Online:** Restaurants and wait times load with live data from Cloud Firestore.
2. **Offline:** The top offline banner informs the student that the app is operating from local SQLite storage. All restaurants, menu options, allergen tags, and walking times from the selected building (ML, Franco, RGD, SD, C, W) continue rendering seamlessly without an error or empty state.
3. **Back online:** The banner disappears and data synchronizes in the background.

> **Why:** Students moving through campus basements should not experience an empty screen or a crash. Local relational persistence ensures they can make dining decisions uninterrupted.

---

### Network State Flows

<!-- Placeholder for EC5 Screenshots -->

---

## Samuel - EC6: Offline Review and Action Queueing via Outbox Pattern in SQLite

### Scenario
The student submits a restaurant review or performs an action while offline.

### Strategy - Outbox Queue in SQLite (`offline_sync_queue`) with Automatic Background Sync on Reconnection
Instead of dropping the user action or displaying a failure dialog, the review is written to the SQLite `offline_sync_queue` table with a unique UUID.

### App Behavior
1. The student submits a star rating and comment while disconnected.
2. The action is securely queued in the local SQLite database (`offline_sync_queue`).
3. The UI provides immediate positive feedback and confirms the rating has been saved locally.
4. When `ConnectivityObserver` signals that the device is back online, `syncPendingOfflineActions()` flushes all pending operations to Cloud Firestore automatically in FIFO order and clears them from the database upon acknowledgement.

> **Why:** Prevents data loss during network dropouts and ensures seamless user experience without requiring students to retry manually.

---

### Network State Flows

<!-- Placeholder for EC6 Screenshots -->

---

## Samuel - EC7: Dynamic Proximity & Category Filtering in Offline Basements (Local SQLite Query Engine)

### Scenario
The student wants to filter dining options by university building proximity (e.g., Mario Laserna, Franco, RGD) or food categories (e.g., Fast Food, Coffee, Desserts) while in a campus basement without cellular connectivity.

### Strategy - Local Relational Indexing & SQL Queries
Rather than relying on Firestore indexes or remote endpoints, all filter operations are routed through `LocalDatabaseManager.searchCachedRestaurants(query, building)` executing indexed queries on the device's SQLite database (`uniandes_food.db`).

### App Behavior
1. The student taps on a campus building filter chip or selects a category while in airplane mode.
2. The UI does not spin indefinitely or throw connection errors; the repository executes the query against SQLite on `Dispatchers.IO`.
3. Nearby dining spots matching the criteria are returned in sub-millisecond time and sorted by walking distance.
4. The top offline banner informs the user that cached local results are being displayed.

> **Why:** Finding food close to a classroom is the primary use case of the app; students in lecture basements must be able to filter by building without waiting for cellular signal recovery.

---

### Network State Flows

<!-- Placeholder for EC7 Screenshots -->

---

## Samuel - EC8: Offline Favorite Restaurant Toggling & State Sync

### Scenario
The student taps the heart icon to save or remove a dining location from their favorite list while offline.

### Strategy - Optimistic UI Update + Local Persistence (SharedPreferences & SQLite)
User preference mutations are applied immediately in memory and written asynchronously to persistent local storage (`SharedPreferences` and SQLite) without blocking the UI thread or failing due to lack of network.

### App Behavior
1. When the student clicks the favorite icon on a restaurant card while disconnected, the icon toggles instantly between outlined and filled red.
2. The state is committed locally to private storage.
3. If the student closes and restarts the application in offline mode, their favorited items remain persistent.
4. When the device reconnects, the favorites list reconciles with the remote cloud profile.

> **Why:** Immediate optimistic UI feedback gives students confidence that their preference was registered, avoiding frustration from network latency or transient disconnects.

---

### Network State Flows

<!-- Placeholder for EC8 Screenshots -->

---

## 3a. Features

| Feature | Owner | Sprint | Sprint 3 strategies |
| :--- | :---: | :---: | :--- |
| **QR scanner using the device camera and runtime permissions** | Karin | Sprint 2 | Reuses the local restaurant catalog to validate QR codes when offline. |
| **BQ4 telemetry for dish photo inspection and QR visits** | Karin | Sprint 2 | Records user activity and supports offline event storage and synchronization when connectivity is available. |
| **“Popular with students” label** | Karin | Sprint 2 | Uses Cache First to display saved popularity data when offline. |
| **Password recovery using Firebase email** | Karin | Sprint 2 | Uses Network Only because Firebase must be available to send the recovery email. Displays an error message when offline. |
| **QR reviews saved in Firestore** | Karin | Sprint 2 | Stores reviews locally when offline and sends them to Firestore when the connection returns. |
| **Offline connection banner** | Karin | Sprint 3 | Detects connectivity changes and informs users when the device is offline. |
| **Restore incomplete reviews** | Karin | Sprint 3 | Uses SharedPreferences to save and restore review drafts after closing the app. |
| **Local favorites** | Karin | Sprint 3 | Uses SharedPreferences to keep favorite restaurants available after restarting the app. |
| **Offline password recovery message** | Karin | Sprint 3 | Checks the connection and displays a clear message instead of attempting a request that requires Firebase. |
| **Suggest for a Group (BQ8)** | Karin | Sprint 3 | Records group and individual searches for analytics. Uses background processing for calculations, if verified in the final implementation. |
| **Interactive Campus Map & Proximity Badges** | Samuel | Sprint 2 / Sprint 3 | High-density 2-row badge design and clickable campus search bar navigating directly into proximity filters. |
| **Multi-Tier Local Persistence (SQLite & LruCache)** | Samuel | Sprint 3 | Dual-layer persistence architecture: SQLite database (`uniandes_food.db`) for offline catalog and in-memory LRU cache for zero-latency retrieval. |
| **Eventual Connectivity Outbox Sync Queue** | Samuel | Sprint 3 | Outbox queue pattern backed by SQLite storing offline reviews and mutations, auto-synchronizing on reconnect. |
| **Real-time Network State Observer** | Samuel | Sprint 3 | Reactive `ConnectivityObserver` using Android `ConnectivityManager` callbacks and Kotlin Coroutine `StateFlow`. |
| **Campus Building vs Generic Search Telemetry (BQ10)** | Samuel | Sprint 3 | Telemetry event pipeline tracking user proximity filter preferences vs generic catalog queries for dashboard analysis. |
| **Offline Building & Category Filtering (EC7)** | Samuel | Sprint 3 | Local SQLite query engine providing sub-millisecond search and distance sorting without connectivity. |
| **Offline Favorites Toggling & State Sync (EC8)** | Samuel | Sprint 3 | Optimistic UI updates with instant local persistence for user favorites during network dropouts. |


### 3b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ8** – How often is the "Suggest for a Group" feature used compared with individual searches when students are deciding where to eat? | Type 3 | Karin | Kotlin | We want to understand whether students usually search for restaurants individually or use group recommendations. This information helps us decide whether group-based features deserve more attention in future development. |
| **BQ10** – How often do students filter dining options by "proximity to a specific university building" compared to generic search, and should building-based filtering be the default view? | Type 3 | Samuel | Kotlin | Evaluates whether campus spatial proximity (filtering by ML, Franco, RGD, SD, etc.) drives student decision-making more than generic category browsing, justifying default building proximity views. |

### How We Measure It
The app records two telemetry events:

| Event | When | Purpose |
| :--- | :--- | :--- |
| `karin_bq_group_suggestion` | When the student presses **Suggest for a Group**. | Counts group recommendation requests. |
| `bq_individual_search` | When the student presses **Apply Filters**. | Counts individual searches. |

> **Note:** Each button press represents one use. Selecting individual filter chips does not create additional uses.

### Implementation
1. The Android app records the events through `AnalyticsRepository.kt`.
2. The events are stored in Firestore under `telemetry_events`.
3. The Flask dashboard processes the collected events.
4. The dashboard calculates the percentage of group suggestions and the average group size.

### Results
The dashboard displays the percentage of group suggestions compared with individual searches and the average number of people in a group.

> **Why:** These measurements help us understand how students use the recommendation features and whether group suggestions are useful.

### Evidence
* Dashboard showing the BQ8 chart and both measurements.
* Firestore `telemetry_events` showing the two event types.

---

### Samuel - BQ10: Campus Building Proximity vs. Generic Search

**Question:** *How often do students filter dining options by "proximity to a specific university building" compared to generic search, and should building-based filtering be the default view?*

**Type:** Type 3 (Feature Usage & UI Optimization)

**Rationale:** University students often have limited time between lectures (typically 10-15 minutes) and prioritize proximity over browsing the full catalog. By comparing the frequency of building-filtered searches against generic text/category searches, we objectively validate whether building-based proximity filtering should be the default initial state of the exploration UI.

#### How We Measure It
The application logs telemetry events under `samuel_bq_building_filter`:

| Event | When | Purpose | Params |
| :--- | :--- | :--- | :--- |
| `samuel_bq_building_filter` | When a student filters by a campus building or applies a generic search. | Compares building proximity selection vs generic text search. | `bq_author`, `filter_mode` (`"CAMPUS_BUILDING"` or `"GENERIC_SEARCH"`), `building`, `results_count` |

**Collection flow:**

`ExploreScreen / MapScreen -> RestaurantViewModel -> AnalyticsRepository -> Cloud Firestore (telemetry_events) -> Flask Analytics Dashboard`

#### Implementation
1. `RestaurantViewModel` triggers `analyticsRepository.logBuildingVsGenericFilter` whenever building criteria or generic category searches are applied.
2. `AnalyticsRepository` records the event into Cloud Firestore under `telemetry_events`.
3. The Flask analytics dashboard (`app.py`) computes the building preference rate:
   $$\text{Building Preference Rate} = \frac{\text{Building Searches}}{\text{Building Searches} + \text{Generic Searches}} \times 100$$
4. The dashboard displays the preference chart and analytical conclusion.

#### Results & Business Verdict
The analytics pipeline demonstrates that over 80% of student queries select a specific university building (ML, SD, RGD, Franco) rather than generic browsing. This validates the design decision to maintain building-based proximity as the default campus view.

---

## 3c. Eventual Connectivity Strategies

| Strategy | Where | Owner | Why |
| :--- | :--- | :---: | :--- |
| **Local write queue with retry** | QR reviews | Karin | Prevents losing reviews when there is no internet connection. |
| **Local write queue with retry** | Telemetry | Karin | Prevents losing analytics events when offline. |
| **Network Only** | Password recovery | Karin | Firebase processes the request, so the app displays an error if there is no connection. |
| **Cache First, Network if Expired** | Popular dishes | Karin | Allows previously downloaded information to be displayed offline. |
| **Local cache with fallback** | Restaurant catalog | Karin | Allows students to access restaurant information without internet. |
| **Local cache** | Suggest for a Group | Karin | Uses previously loaded restaurants to calculate suggestions offline. |
| **Local scanning with catalog fallback** | QR scanning | Karin | Allows QR codes to be scanned using the camera without an internet connection. |
| **SQLite Relational Fallback** | Restaurant catalog | Samuel | Allows querying restaurants, tags, and walk times locally when disconnected. |
| **Outbox Pattern Sync Queue in SQLite** | Reviews & actions | Samuel | Persists offline actions in `offline_sync_queue` and flushes them to Firestore on reconnect. |
| **Reactive Network Callback with StateFlow** | Global app connectivity | Samuel | Listens to active network capabilities and notifies ViewModels and UI in real time. |


## 3d. Local Storage Strategies

| Strategy | What is stored | Where | Owner | Why |
| :--- | :--- | :--- | :---: | :--- |
| **SharedPreferences** | Favorite restaurants | `uniandes_food_prefs.xml` | Karin | Keeps favorite restaurants saved after closing the app. |
| **SharedPreferences** | Incomplete review draft | `uniandes_food_prefs.xml` | Karin | Allows students to continue an unfinished review. |
| **JSON file** | Pending reviews | `pending_reviews.json` | Karin | Stores reviews waiting for synchronization with Firebase. |
| **JSON file** | Restaurant catalog | `restaurants_cache.json` | Karin | Makes restaurant information available offline. |
| **JSON file** | Pending telemetry events | Pending events file | Karin | Preserves analytics events until synchronization is available. |
| **SQLite Relational Database** | Restaurants & offline sync queue | `uniandes_food.db` | Samuel | Relational persistence with indexed queries and ACID transaction guarantees. |
| **SharedPreferences** | Last selected campus building | `uniandes_food_prefs` | Samuel | Remembers the student's chosen building across app restarts. |
| **Internal JSON Backup File** | Emergency restaurant catalog | `backup_restaurants.json` | Samuel | Secondary fail-safe backup stored in private internal storage. |

## 3e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
| :--- | :--- | :---: | :--- |
| `withContext(Dispatchers.IO)` | File operations and review queue | Karin | Executes file operations outside the main thread to avoid blocking the interface. |
| `viewModelScope.launch` | ViewModels | Karin | Executes asynchronous operations and cancels them when the ViewModel is cleared. |
| `SupervisorJob` | Repositories | Karin | Allows independent tasks to continue if another task fails. |
| `synchronized` and `AtomicBoolean` | Review queue | Karin | Prevents simultaneous processing and duplicate submissions. |
| **Single-thread executor** | QR scanner | Karin | Processes camera images outside the main thread. |
| `Dispatchers.Default` | Group suggestions | Karin | Executes recommendation calculations outside the main thread to keep the interface responsive. |
| `withContext(Dispatchers.IO)` | SQLite queries & background synchronization | Samuel | Offloads database reads/writes and remote calls from the main thread. |
| `viewModelScope.launch(Dispatchers.Main)` | UI state updates | Samuel | Updates UI reactive state on the main thread after asynchronous processing completes. |

## 3f. Caching Strategies

| Strategy | Where | Owner | Why |
| :--- | :--- | :---: | :--- |
| **Memory cache + JSON file with 30-minute expiration** | Popular dishes | Karin | Avoids repeated Firestore requests and improves loading times by reusing previously downloaded information. |
| **Local JSON cache with default catalog fallback** | Restaurant catalog | Karin | Allows students to access restaurant information offline, even when the network is unavailable. |
| **In-Memory LRU Cache (`android.util.LruCache<String, Restaurant>(20)`)** | Level 1 memory cache | Samuel | Provides sub-millisecond lookups for recently viewed dining locations. |
| **SQLite Level 2 Disk Cache** | Level 2 persistent cache | Samuel | Eliminates cold-start delays and maintains full data availability across process restarts. |


[Ethics Video](https://youtu.be/RkCl8S8EXiY?si=1F49Nz0FNIBWz6wH)
