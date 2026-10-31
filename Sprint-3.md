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

⚠️ **Pending:** Add screenshots of Explore online, offline and after reconnecting, and test the full scenario on a real device.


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


### 3b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ9** – How often do students use the allergen and dietary restriction filters compared to the other filters in the app, and which restrictions are selected the most? | Type 3 | Juan José Ortiz | Flutter | Shows whether dietary filters are a feature students actually rely on when choosing where to eat, and which restrictions matter most, so the team can decide which dietary information to prioritize for each restaurant. |


| **BQ3** – Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences? | Type 2 | Catalina Álvarez | Flutter | Helps identify which restaurant information students pay attention to the most, so we can decide what should be easier to find in the app. |


### 3c. Eventual Connectivity Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Cached data with offline label + live update | Profile – review count | Juan José Ortiz | See EC1 |
| Queued write with pending-sync state | Profile – preferred building | Juan José Ortiz | See EC2 |
| Cached data with offline notice + recovery on reconnect (`connectivity_plus`) | Campus map – restaurants and tiles | Juan José Ortiz | See EC3 |

| Firestore cache with a visible status message and automatic updates | Explore – restaurant results | Catalina Álvarez | Allows students to see saved restaurant information and know when it may be outdated. See EC4. |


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

**Validation:** After combining this feature with the changes from the team, all 38 automated tests passed.

⚠️ **Pending:** Test that the filters remain saved after restarting the app on a real device.


### 3e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Background isolate with `compute()` | `FilterSuggestionService.suggest`, `BQ6AnalyticsService.aggregate`, `BQ9AnalyticsService.aggregate` | Juan José Ortiz | Processing the telemetry history runs off the UI threadso the app never freezes |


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

⚠️ **Pending:** Test the caching behavior in the running application.

[Ethics Video](https://youtu.be/RkCl8S8EXiY?si=1F49Nz0FNIBWz6wH)


