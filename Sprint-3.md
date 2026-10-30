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


# 3. 

### 3a. Features

| Feature | Owner | Sprint | Sprint 3 strategies |
|---|---|---|---|
| Campus map with GPS / building location | Juan José Ortiz | 2 | Eventual connectivity (in progress) |
| Explore filter suggestions (smart feature) | Juan José Ortiz | 2 | Multi-threading |
| Profile + preferred building (authentication) | Juan José Ortiz | 2 | Eventual connectivity |

### 3b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| TODO | TODO | Juan José Ortiz | Flutter | TODO |

### 3c. Eventual Connectivity Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Cached data with offline label + live update | Profile – review count | Juan José Ortiz | See EC1 |
| Queued write with pending-sync state | Profile – preferred building | Juan José Ortiz | See EC2 |

### 3d. Local Storage Strategies

| Strategy | What is stored | Where | Owner | Why |
|---|---|---|---|---|
| | | | | |

### 3e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Background isolate with `compute()` | `FilterSuggestionService.suggest`, `BQ6AnalyticsService.aggregate`, `BQ9AnalyticsService.aggregate` | Juan José Ortiz | Processing the telemetry history runs off the UI threadso the app never freezes |


### 3f. Caching Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| | | | |