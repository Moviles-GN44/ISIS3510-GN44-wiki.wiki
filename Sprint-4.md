# Flutter app

# Sprint 2 and Sprint 3 features

All core features from Sprint 2 (authentication, campus map with GPS and walking distances, Explore filters, restaurant detail, QR scanner and reviews, profile) and Sprint 3 (local storage of Explore filters, restaurant caching, offline map tiles, filter suggestions, preferred building with offline sync, eventual connectivity for the map, profile, QR scan and reviews) are preserved and operational in Sprint 4.

### Changes from Sprint 3 APK Feedback

| Sprint 3 bug | Root cause | Sprint 4 fix | Owner |
|---|---|---|---|
| A new review did not appear in the restaurant detail | The detail showed the copy of the restaurant it was opened with | The detail listens to the restaurant's reviews and its rating/count in Firestore, and marks reviews written offline as Pending ([#86](https://github.com/Moviles-GN44/Flutter-app/issues/86)) | Juan José Ortiz |
| The offline message was not shown in every view | Only some screens listened to the connection state | One shared connectivity listener and an offline banner in Favorites, Profile, restaurant detail, QR scan, write review, login and register | Juan José Ortiz |
| The filter button on the map did nothing | Its `onPressed` was empty | It opens Explore on the filter menu | Juan José Ortiz |

# 1. Value proposition

### Original Value Proposition

- Help university students make faster and better-informed dining decisions.
- Centralize restaurant information that was previously fragmented.
- Consider students' available time, budget, location and dietary preferences.

### Final Implementation

| User need | Implemented functionality |
|---|---|
| Finding nearby restaurants | Campus map and walking distances |
| Finding affordable options | Price and budget filters |
| Avoiding long lines | Waiting time estimates and restaurant alternatives |
| Finding suitable food | Category and dietary filters |
| Comparing dining options | Compare Restaurants |
| Finding the best time to eat | Best time to go |
| Accessing information with limited connectivity | Local storage, caching and eventual connectivity |
| Keeping track of my own reviews and whether they were sent | My Reviews |

### Revenue Model

- Aggregated analytics for restaurant partners.
- Identification of student preferences and dining patterns.
- Identification of gaps between demand and restaurant coverage through BQ12.
- Payment method preferences of students compared with what restaurants accept, through BQ13.

### Collected Data

- Sprint 3 BQ7: 75 feature interactions from 2 users. The QR scanner was the least-used functionality (5.3%).
- Sprint 4 BQ11: 19 waiting-time reports, identifying 13:00 and 19:00 as potential hours for suggesting alternatives.
- Sprint 4 BQ12: 21 recorded searches and 7 registered restaurants. Vegan options showed the largest positive demand gap (+4.8 percentage points).
- Sprint 4 BQ13: 7 searches with a payment filter and 7 registered restaurants. Cards was the most requested method (5 of 7 searches), and all 7 restaurants accept Cash, Cards and Nequi, so 100% of the searches could be served.

### Original Proposal vs. Final Implementation

- Centralized restaurant information: implemented.
- Context-aware dining recommendations: implemented.
- Restaurant comparison: implemented.
- Offline access to previously loaded information: implemented.
- Business analytics: partially implemented.
- Commercial validation of the revenue model: not established.

### Catalina – Compare Restaurants

Compare Restaurants allows students to compare two dining options without opening each restaurant profile separately. It brings together average price, walking time, waiting time, ratings and dietary options in one view.

This supports our original value proposition by helping students make better-informed dining decisions based on their available time, budget and preferences.

### Catalina – BQ12

BQ12 supports our proposed revenue model by identifying gaps between student preferences and the current restaurant catalog.

From 21 recorded searches and 7 registered restaurants, vegan options showed the largest positive demand gap (+4.8 percentage points).

This information could help restaurant partners identify opportunities to expand their offerings. More data is needed before making business decisions.

### Juan José – My Reviews

My Reviews lets students see every review they wrote, with its rating, comment and date, and whether it already reached the server (Sent) or is still saved on the phone (Pending).

This supports our value proposition because reviews are the source of the wait times, ratings and recommendations that other students use. Students can confirm that their contribution was published, even when they wrote it without a connection.

### Juan José – BQ13

BQ13 supports our proposed revenue model by comparing the payment methods students look for with the ones restaurants accept.

From 7 searches with a payment filter and 7 registered restaurants, Cards was the most requested method (5 of 7 searches). All 7 restaurants accept Cash, Cards and Nequi, so there is no coverage gap today: every search could be served.

This information could help restaurant partners decide which payment methods to keep or enable. Any restaurant added to the catalog should accept cards. More data is needed before making business decisions.

# 2. Micro-optimization

### Felipe – Review parsing in ReviewRepository.getReviews

**Problem:** The loop called doc.data() three times per review, and each call builds a new map of the whole document. It also rebuilt WaitTime.values.asNameMap() on every iteration. Now each document is read once and the name map is created only once.

**Before:**

```dart
for (final doc in snapshot.docs)
  if (WaitTime.values.asNameMap().containsKey(doc.data()['waitTime']))
    Review.fromMap(
      doc.data(),
      createdAt: (doc.data()['createdAt'] as Timestamp?)?.toDate(),
    ),
```

**After:**

```dart
for (final doc in snapshot.docs)
  if (doc.data() case final data
      when WaitTime.names.containsKey(data['waitTime']))
    Review.fromMap(
      data,
      createdAt: (data['createdAt'] as Timestamp?)?.toDate(),
    ),
```

**Profiling:** Flutter DevTools → Performance → Timeline Events, event ReviewRepository.parseReviews.

| Tap | Before | After |
|---|---|---|
| 1 | 130 µs | 67 µs |
| 2 | 257 µs | 115 µs |
| 3 | 46 µs | 82 µs |
| **Average** | **144 µs** | **88 µs** |

**Before**

<img width="1000" alt="Before" src="https://github.com/user-attachments/assets/fe881936-e916-4ee5-807d-c8f3a91c6ca9" />

**After**

<img width="1000" alt="After" src="https://github.com/user-attachments/assets/b2a9dfd5-7f04-4e16-8f58-16282983feb9" />


### Catalina – Restaurant results processing in ExploreViewModel

**Problem:** The results getter recalculated restaurant distances, filtered restaurants and sorted them every time it was accessed, even when the data had not changed.

**Before:**

```dart
final measured = [
  for (final r in _restaurants) _location.measure(r)
];

return measured.where(_filters.matches).toList()
  ..sort((a, b) =>
    a.distanceMeters.compareTo(b.distanceMeters));
```

**After:**

```dart
final cached = _cachedResults;
if (cached != null) return List<Restaurant>.of(cached);

final measured = [
  for (final r in _restaurants) _location.measure(r)
];

final results = measured.where(_filters.matches).toList()
  ..sort((a, b) =>
    a.distanceMeters.compareTo(b.distanceMeters));

_cachedResults = results;
return List<Restaurant>.of(results);
```

**Strategy:** An in-memory cache stores the processed results. The cache is invalidated whenever restaurant data, selected filters or user location changes.

**Performance benchmark:** Both versions were evaluated using Dart's Stopwatch, with 20 simulated restaurants, 1,000 warm-up iterations and 10,000 measured iterations.


| Metric | Before | After |
|---|---|---|
| Restaurants | 20 | 20 |
| Iterations | 10,000 | 10,000 |
| Total execution time | 72,466 µs | 11,088 µs |
| Average execution time | 7.247 µs | 1.109 µs |
| Distance calculations | 200,000 | 0 |
| Execution time reduction | — | 84.70% |


**Before**

<img width="387" height="177" alt="MicroOptimizationBefore" src="https://github.com/user-attachments/assets/eb6d6e92-b216-4f9c-b52d-cf199b020941" />


**After**

<img width="822" height="181" alt="MicroOptimizationAfter" src="https://github.com/user-attachments/assets/8050cd99-16a8-48e4-9de0-d247eba38ad2" />



**Justification:** The optimization reduced execution time by 84.70% in the local benchmark, making repeated access to restaurant results approximately 6.54 times faster.

Distance calculations decreased from 200,000 to 0 during the measured iterations because the processed results were already cached. When restaurant data, filters or user location change, the results are recalculated.


**Testing:** All 7 optimization tests passed. The tests verified cache reuse, filter changes, location changes, server updates and protection against external list modifications. Flutter static analysis reported no issues.


**Evidence:**

- [Issue #71](https://github.com/Moviles-GN44/Flutter-app/issues/71)
- [Before commit](https://github.com/Moviles-GN44/Flutter-app/commit/40937a1)
- [After commit](https://github.com/Moviles-GN44/Flutter-app/commit/05ae1bb)



### Juan José – Nearby restaurants in CampusMapViewModel

**Problem:** The map reads three values from `CampusMapViewModel` on every rebuild: the nearby restaurants, the closest restaurant and the building where the student is. They were getters, so every read filtered the restaurants, sorted them by distance and measured the distance to every campus building again. The map rebuilds many times without new data (tapping a pin, switching tabs, connectivity changes, tile errors), so the same calculation was repeated with the same data.

**Optimization:** The three values are computed once in `_updateDerived()`, only when the restaurants arrive from Firestore or the student's location changes. The getters just return the stored values. The new loop also goes through the restaurants once to find both the nearby ones and the closest one (before it was two passes).

**Before:**

```dart
String? get currentBuilding {
  if (!isUsingGps) return locationLabel;
  String? closest;
  var closestMeters = double.infinity;
  for (final entry in campusBuildings.entries) {
    final meters = _distance(userLocation, entry.value);
    if (meters < closestMeters) {
      closest = entry.key;
      closestMeters = meters;
    }
  }
  return closestMeters <= _buildingRadiusMeters ? closest : null;
}

List<Restaurant> get nearbyRestaurants {
  return [
    for (final r in _restaurants)
      if (r.walkingMinutes <= nearbyMinutes) r,
  ]..sort((a, b) => a.distanceMeters.compareTo(b.distanceMeters));
}

Restaurant? get closestRestaurant {
  if (_restaurants.isEmpty) return null;
  return _restaurants.reduce(
    (a, b) => a.distanceMeters <= b.distanceMeters ? a : b,
  );
}
```

**After:**

```dart
String? get currentBuilding => _currentBuilding;
List<Restaurant> get nearbyRestaurants => _nearby;
Restaurant? get closestRestaurant => _closest;

// Called only from _onRestaurants (new Firestore data)
// and _onLocationChanged (new location).
void _updateDerived() {
  Timeline.timeSync('CampusMapViewModel.updateDerived', () {
    Restaurant? closest;
    final nearby = <Restaurant>[];
    for (final r in _restaurants) {
      if (closest == null || r.distanceMeters < closest.distanceMeters) {
        closest = r;
      }
      if (r.walkingMinutes <= nearbyMinutes) nearby.add(r);
    }
    nearby.sort((a, b) => a.distanceMeters.compareTo(b.distanceMeters));
    _nearby = nearby;
    _closest = closest;
    _currentBuilding = _findCurrentBuilding();
  });
}
```

**Profiling:** Flutter DevTools → Performance → Timeline Events, event `CampusMap.readNearby` (what the map reads from the view model on each build). Android emulator in debug mode, same test before and after: 30 map rebuilds switching between the Map tab and other tabs.

| Event | Before | After |
|---|---|---|
| 1 | 63 µs | 51 µs |
| 2 | 59 µs | 13 µs |
| 3 | 50 µs | 11 µs |

| All 30 events (DevTools Slices table) | Avg wall duration | Total |
|---|---|---|
| Before | **0.277 ms** | 8.309 ms |
| After | **0.052 ms** | 1.566 ms |

**Before**

<img width="1000"  alt="antes_1_63us" src="https://github.com/user-attachments/assets/de3b7734-4f25-4737-ad67-fe60bdd1be0e" />
<img width="1000"  alt="antes_resumen_30_eventos" src="https://github.com/user-attachments/assets/0f9d112d-3126-4adf-880d-3a946e97c8cb" />

**After**

<img width="1000"  alt="despues_2_13us" src="https://github.com/user-attachments/assets/adcfcb5e-9a3a-48ea-a02c-4717b96d4bf6" />
<img width="1000"  alt="despues_resumen_30_eventos" src="https://github.com/user-attachments/assets/a3781e10-b161-45fe-8100-383f92be860f" />

**When the location changes:** the calculation does not disappear, it runs once in `updateDerived`. Same GPS route before and after (12 positions):

| | What runs on each location change | Average |
|---|---|---|
| Before | `CampusMap.readNearby` (computes inside the read) | 186 µs |
| After | `updateDerived` + `CampusMap.readNearby` | 136 µs + 36 µs = 172 µs |

<img width="1000"  alt="ubicacion_antes_resumen" src="https://github.com/user-attachments/assets/1dec2142-7a5d-44ad-ac99-c49adef4e5d8" />
<img width="1000"  alt="ubicacion_despues_resumen" src="https://github.com/user-attachments/assets/224a9140-e118-47a5-9afd-3fd0b1ff0e5a" />

**Justification:**

- Rebuilds without new data are about 5× faster (277 µs → 52 µs), and they are the most frequent case.
- Location changes cost about the same (186 µs → 172 µs), so nothing gets slower.## 
- These are microseconds inside a 16 ms frame: the optimization removes repeated work, it does not fix a visible lag.

# 3. New views


### Felipe – Best time to go

Opened from the Best time to go button in the restaurant detail. It shows the wait time reported in the reviews for each hour and recommends the quietest hour from now on.

| Best time to go | Reports | No reports |
|---|---|---|
| <img width="230" alt="image" src="https://github.com/user-attachments/assets/da13e097-a22c-4c31-a835-6184d11779a4" />| <img width="230" alt="image" src="https://github.com/user-attachments/assets/642dc97c-87ac-4907-bff0-4083cec27e50" /> | <img width="230" alt="image" src="https://github.com/user-attachments/assets/b7bd7ffe-6c81-486f-a2c6-fb8bc042311a" />|



### Catalina – Compare Restaurants

- Opened from the Compare Restaurants button in Explore.
- Allows students to select two different restaurants.
- Displays average price, walking time, waiting time, rating and dietary options side by side.
- Allows students to clear the comparison and select different restaurants.

**Implementation:**

- RestaurantComparison
- ComparisonViewModel
- CompareRestaurantsScreen
- ExploreScreen


| Explore | Restaurant selection | Comparison |
|---|---|---|
| <img width="230" src="https://github.com/user-attachments/assets/2861d6eb-37fa-4a96-a70d-1c69069e13aa" /> | <img width="230" src="https://github.com/user-attachments/assets/ba545260-6257-40f3-8c35-ee9a6c04f1e2" /> | <img width="230" src="https://github.com/user-attachments/assets/db42308d-01e3-423f-89c6-33c80ee22fa7" /> |
| Compare Restaurants button | Restaurant selectors | Completed comparison |


**Evidence:** [PR #66 – Compare Restaurants](https://github.com/Moviles-GN44/Flutter-app/pull/66)
**Design justification:**

- Side-by-side layout for direct comparison.
- Consistent typography and colors with the existing app.
- Restaurant selectors prevent comparing the same restaurant twice.
- Clear comparison button allows students to start another comparison.
- Missing restaurant information is handled explicitly.

**Architecture:**

| Component | Responsibility |
|---|---|
| RestaurantComparison | Represents the selected pair of restaurants |
| ComparisonViewModel | Manages the selected restaurants and comparison state |
| CompareRestaurantsScreen | Displays the comparison and handles user interactions |
| ExploreScreen | Provides access to the comparison view |

**Testing:** All 10 ComparisonViewModel tests passed, including restaurant selection, duplicate prevention, comparison of attributes and data updates. Flutter static analysis reported no issues.

**Additional evidence:** [Issue #73 – Comparison tests](https://github.com/Moviles-GN44/Flutter-app/issues/73)


### Juan José – My Reviews
- Opened from the My reviews item in Profile, which also shows how many reviews the student has.
- Shows Total, Average and Pending at the top.
- Lists every review of the student: restaurant, stars, comment, date and "Verified visit" when it was written with the QR code.
- Each review has a Sent or Pending tag. Pending reviews were written offline and are sent automatically when the connection is back.
- Mirror of the My Reviews view of the Kotlin app.

**Implementation:**

- MyReview, MyReviewsSummary
- MyReviewsRepository, MyReviewsStore
- MyReviewsViewModel
- MyReviewsScreen
- ProfileScreen

<table>
<tr>
<th align="center">Profile</th>
<th align="center">My Reviews</th>
<th align="center">Offline</th>
</tr>
<tr>
<td align="center"><img width="230" alt="Profile" src="https://github.com/user-attachments/assets/7e8153fa-4d84-4472-9072-9544ba094f1f" /></td>
<td align="center"><img width="230" alt="My Reviews" src="https://github.com/user-attachments/assets/6e09e526-70fe-4b20-87ed-ea671c2c1985" /></td>
<td align="center"><img width="230" alt="Offline" src="https://github.com/user-attachments/assets/ed0c9302-b7df-4b64-b870-46642a20e1b6" /></td>
</tr>
<tr>
<td align="center">My reviews entry in the profile</td>
<td align="center">List with Sent tags and stats</td>
<td align="center">Offline · reviews saved on the phone</td>
</tr>
</table>

**Design justification:**

- Same stats layout as the Kotlin view (Total, Average, Pending), so both apps look alike.
- Sent and Pending use the same green and amber colors as the wait time tags.
- Pending reviews go first because they have no server date yet.
- Restaurant names are resolved from the restaurant ID, so the list is readable even for reviews written in the Kotlin app.
- Empty state invites the student to scan a QR code to write the first review.

**Architecture:**

| Component | Responsibility |
|---|---|
| MyReview / MyReviewsSummary | One review and the totals shown at the top |
| MyReviewsRepository | Listens to the student's reviews in Firestore, resolves restaurant names and builds the summary |
| MyReviewsStore | SQLite database with the last synced list |
| MyReviewsViewModel | View state: list, offline notice, last sync |
| MyReviewsScreen | Displays the stats and the list |
| ProfileScreen | Opens My Reviews |


# 4. Eventual connectivity scenarios

### Felipe – EC8: Opening Best time to go offline

**Scenario:** The student opens Best time to go with no connection, or loses it while the view is open.

**Strategy – Saved profile + offline label + automatic reload:** The view shows the profile saved on the phone and marks it as offline. It listens to the network state with connectivity_plus and reloads by itself when the connection is back.

**App behavior:**
1. Offline, the view shows the saved chart with **"Offline · the wait times may be outdated"**.
2. If the restaurant was never loaded with internet, it shows **"Offline · connect once to load the wait time reports"**.
3. When the connection is back, the data reloads and the notices disappear.

**Why:** Saved data is better than an empty screen, but wait times change quickly, so the student must know they may be outdated.

**Eventual connectivity evidence:**

| Online | Offline | Back online |
|---|---|---|
| <img width="250" alt="image" src="https://github.com/user-attachments/assets/9f21846f-e1df-46f4-a9d7-a7060b369956" />| <img width="250" alt="image" src="https://github.com/user-attachments/assets/df5b83d5-e130-4afd-a842-da4324fa15d0" /> | <img width="250" alt="image" src="https://github.com/user-attachments/assets/728cee4d-41e5-4939-8603-a76d7732e62a" /> |
| Best Time to Go displaying available restaurant data. | Previously saved waiting time information with an offline notification. | Information automatically refreshed after restoring connectivity. |



### Catalina – EC9: Comparing restaurants offline

**Scenario:** The student wants to compare two restaurants but loses internet connection while using the app.

**Strategy – Cached data + visible status + automatic updates:**

- Reuse restaurant data already available in Explore.
- Use Firestore snapshot metadata (`isFromCache`).
- Display a message when using saved information.
- Listen for restaurant updates without making additional independent Firestore requests.

**App behavior:**

1. Online, the student selects two restaurants and compares their information.
2. When cached data is available, the student can continue comparing restaurants.
3. The view displays **"Showing saved restaurant data. Updates may be pending."**
4. If there is insufficient restaurant information, the view informs the student.
5. When Firestore receives updated information, the comparison updates automatically.

**Why:** Students should be able to compare available dining options even when connectivity is limited, while knowing that restaurant information may be outdated.

**Implementation:**

- ExploreViewModel
- ComparisonViewModel
- CompareRestaurantsScreen
**Data flow:**

CampusRestaurantsRepository → ExploreViewModel → ComparisonViewModel → CompareRestaurantsScreen

**Implementation details:**

- The comparison view listens to changes from ExploreViewModel.
- Restaurant selections are preserved by ID when the restaurants remain available.
- Cache metadata is propagated to ComparisonViewModel.
- The listener is removed when the comparison view is closed.
- No additional Firestore subscription is created by the comparison screen.

**Limitations:**

- Offline comparison depends on previously available restaurant data.
- Cached waiting times, prices and ratings may be outdated.
- A selection may be cleared if the corresponding restaurant is no longer available in the results.
**Evidence:** [PR #68 – Eventual Connectivity](https://github.com/Moviles-GN44/Flutter-app/pull/68)

**Testing:** All 10 ComparisonViewModel tests passed, including cached restaurant availability, selection preservation, updated prices and walking times, and removal of unavailable restaurants.

**Additional evidence:** [Issue #73 – Automated tests](https://github.com/Moviles-GN44/Flutter-app/issues/73)



| Online | Offline | Back online |
|---|---|---|
| <img width="230" src="https://github.com/user-attachments/assets/3f6f7d66-cad1-438f-ac78-3e9ab6e12d45" /> | <img width="230" src="https://github.com/user-attachments/assets/45561b10-7a33-40c0-acf8-5999b1db9cba" /> | <img width="230" src="https://github.com/user-attachments/assets/e1471742-878c-473f-affc-ac2c0aa11c55" /> |
| Normal comparison | Cached data warning | View after reconnection |

### Juan José – EC10: Opening My Reviews offline

**Scenario:** The student opens My Reviews with no connection, or writes a review offline and then opens My Reviews to check it.

**Strategy – Firestore cache + visible pending state + automatic update:**

- Listen to the student's reviews with `snapshots(includeMetadataChanges: true)`.
- Mark the reviews with `hasPendingWrites` as Pending.
- Show the list saved on the phone (SQLite) when the Firestore cache is empty.
- Detect connectivity changes with `connectivity_plus` to show or hide the offline notice.

**App behavior:**

1. Offline, the view shows the saved reviews with **"Offline · showing the reviews saved on this phone"** and **"Last synced on …"**.
2. A review written offline appears as **Pending**, with **"1 review is saved on this phone and will be sent automatically when you are back online."**
3. If the reviews were never loaded with internet, it shows **"Offline · connect once to load your reviews"**.
4. When the connection is back, it shows **"Back online · updating your reviews…"**, the Pending reviews change to **Sent** by themselves and the notices disappear.

**Why:** Students write reviews right after eating, often in basements or crowded places with bad signal. They need to know whether their review was published or is still waiting, instead of writing it twice.

**Implementation:**

- MyReviewsRepository.watch
- MyReviewsViewModel
- MyReviewsScreen

<table>
<tr>
<th align="center">Offline</th>
<th align="center">Pending</th>
<th align="center">Back online</th>
</tr>
<tr>
<td align="center"><img width="230" alt="Writing a review offline" src="https://github.com/user-attachments/assets/258be34a-4dea-4078-b03a-7afeb9c577c6" /></td>
<td align="center"><img width="230" alt="Pending review" src="https://github.com/user-attachments/assets/3c7e2d42-4f1b-4ef9-82c8-2fe10d71c446" /></td>
<td align="center"><img width="230" alt="Review synced" src="https://github.com/user-attachments/assets/2898da55-a460-4e08-a9e9-49e853bbaf78" /></td>
</tr>
<tr>
<td align="center">The student writes a review without a connection</td>
<td align="center">My Reviews shows it as Pending</td>
<td align="center">Back online, it changes to Sent automatically</td>
</tr>
</table>

**Evidence:** [Issue #76 – Eventual connectivity: My Reviews offline](https://github.com/Moviles-GN44/Flutter-app/issues/76)

# 5. Sprint 4 Deliverable

### 5a. Features

| Feature | Owner | Sprint 4 strategies |
|---|---|---|
| Best time to go: wait time per hour | Felipe Boada | Multi-threading, Caching, Local Storage, Eventual connectivity |
| Compare Restaurants: side-by-side restaurant comparison | Catalina Álvarez | Eventual Connectivity, Firestore cache reuse |
| My Reviews: the student's reviews with Sent / Pending state | Juan José Ortiz | Eventual connectivity, Local storage (SQLite), Multi-threading, Caching |

### 5b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ11** – At which times of the day should the app suggest alternative restaurants to students so that demand is distributed and fewer students arrive at places with long lines or unavailable items? | Type 4 | Felipe Boada | Flutter | Shows at which hours restaurants get congested, so the app knows when to suggest alternatives and spread the demand. |
| **BQ12** – Which food categories and dietary preferences are most demanded by students but least covered by the restaurants currently registered in the app? | Type 4 | Catalina Álvarez | Flutter | Identifies gaps between student preferences and restaurant offerings to support business decisions. |
| **BQ13** – Which payment methods do the restaurants around campus actually accept, and how far is that from the methods students say they prefer to use? | Type 5 | Juan José Ortiz | Flutter | Compares the payment methods students look for with the ones restaurants accept, to tell restaurant partners which methods to keep or enable. |

#### Felipe – BQ11

| Event / Source | When | Params |
|---|---|---|
| best_time_viewed | A student opens Best time to go | restaurantId, hour, userId |
| reviews | A student publishes a review | waitTime, createdAt |

**Collection flow:**

BestTimeScreen → PeakHoursViewModel → TelemetryService → Cloud Firestore (telemetry_events) → Analytics dashboard

**Processing:** The dashboard groups the wait reports by hour and computes the share of reports over 15 min. An hour is marked for suggesting alternatives when it has at least 3 reports and 50% or more are over 15 min.

**Results:** From 19 reports, alternatives should be suggested at 13:00 and 19:00. More data is needed before making decisions.

<img width="872" height="263" alt="image" src="https://github.com/user-attachments/assets/645cbcb2-b76f-4d9e-907a-68dc39af08f2" />


#### Catalina – BQ12



| Event / Source | When | Params |
|---|---|---|
| filter_applied | A student applies filters in Explore | filterType, value, applyId, filtersCount |
| restaurants | Restaurant information is registered in Firestore | category, isVeganFriendly, isGlutenFreeFriendly, isLactoseFreeFriendly |

**Collection flow:**

Explore → ExploreViewModel → TelemetryService → Cloud Firestore (telemetry_events) → Analytics dashboard

**Processing:**

- Identify unique filter applications using applyId.
- Calculate the percentage of searches requesting each food category or dietary preference.
- Calculate the percentage of restaurants offering each option.
- Calculate the difference between demand and restaurant coverage.
- Identify the options with the largest positive gaps.

**Why:** Identify dining preferences that are not sufficiently covered by the current restaurant catalog and support aggregated analytics for restaurant partners.
**Type 4 justification:**

- BQ12 goes beyond measuring how often filters are used.
- It combines student interaction data with the restaurant catalog.
- It supports business decisions about which dining options should be added or promoted.
- It can provide useful aggregated information to restaurant partners.

**Metrics:**

| Metric | Calculation |
|---|---|
| Demand | Searches requesting the option / Total recorded searches × 100 |
| Supply | Restaurants offering the option / Total registered restaurants × 100 |
| Demand gap | Demand percentage - Supply percentage |

**Interpretation:**

A positive gap indicates that the option represents a greater share of recorded searches than of registered restaurant offerings.

**Limitations:**

- Filter applications represent observed preferences, not confirmed purchases.
- Restaurant coverage is limited to the registered catalog.
- Multiple dietary preferences may be selected in the same search.
- A larger sample is needed before making business decisions.
**Results:** From 21 recorded searches and 7 registered restaurants, vegan options had the largest positive gap between demand and coverage (+4.8 percentage points). No events were excluded due to missing applyId. More data is needed before making business decisions.

**Dashboard evidence:** <img width="1152" height="422" alt="image" src="https://github.com/user-attachments/assets/7739467e-4917-440a-8f4d-2abfdde029c8" />

**Evidence:** [Issue #69 – BQ12](https://github.com/Moviles-GN44/Flutter-app/issues/69)

#### Juan José – BQ13

| Event / Source | When | Params |
|---|---|---|
| filter_applied (filterType = payment) | A student applies filters in Explore with a payment method | filterType, value (Cash, Cards, Nequi), applyId, filtersCount, userId |
| restaurants | Restaurant information registered in Firestore | paymentMethods |

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0612e22e-d393-4f70-87ef-09f3bf0eb64e" />


**Evidence:** [Issue #80 – BQ13 payment methods demand vs supply](https://github.com/Moviles-GN44/Flutter-app/issues/80)


**Collection flow:**

Explore → ExploreViewModel → TelemetryService → Cloud Firestore (telemetry_events) → Analytics dashboard

**Processing:**

- Group the `filter_applied` events with `filterType = payment` by `applyId`, so each search counts once.
- For each method, count the searches that asked for it.
- For each method, count the restaurants that accept it (`paymentMethods`).
- Find the method with the most searches per accepting restaurant (the least covered).
- Calculate the % of searches that at least one restaurant can serve, with the same rule as the Explore filter (the restaurant accepts at least one of the requested methods).

**Metrics:**

| Metric | Calculation |
|---|---|
| Searches per method | Searches that requested the method |
| Restaurants per method | Restaurants that accept the method |
| Least covered method | Highest searches / restaurants ratio |
| Searches that can be served | Searches with at least one matching restaurant / searches with a payment filter × 100 |

**Type 5 justification:**

- It combines student behavior (filters) with the restaurant catalog (payment methods).
- The answer is useful outside the app: restaurant partners can decide which payment methods to keep or enable.

**Results:** From 7 searches with a payment filter and 7 registered restaurants, Cards was the most requested method (5 searches), followed by Cash (1) and Nequi (1). All 7 restaurants accept the three methods, so 100% of the searches could be served and there is no coverage gap today. The preference for cards suggests that any restaurant added to the catalog should accept them. More data is needed before making business decisions.  


### 5c. Eventual Connectivity Strategies

#### Felipe – Best Time to Go local storage

| Before closing the app | After reopening the app offline |
|---|---|
| <img width="219" height="253" alt="image" src="https://github.com/user-attachments/assets/ae4fb65b-8149-4ac8-a4ee-155d5d1d09cc" /> | <img width="219" height="253" alt="image" src="https://github.com/user-attachments/assets/e7669009-33de-4aa9-9e96-077999f7b305" /> |
| Waiting time information retrieved and saved locally. | Previously saved information retrieved from the local JSON file. |

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Saved profile + offline label + automatic reload | Best time to go | Felipe Boada | See EC8 |
| Cached data + visible status + automatic updates | Compare Restaurants | Catalina Álvarez | Students can compare previously loaded restaurant information without an active connection. See EC9 |
| Firestore metadata (`hasPendingWrites`) + offline notice + automatic update | My Reviews | Juan José Ortiz | Students know whether each review was sent or is waiting to be sent. See EC10 |
| Cached data with offline label + live update (Sprint 3 – retained) | Profile – review count | Juan José Ortiz | See Sprint 3 EC1 |
| Queued write with pending-sync state (Sprint 3 – retained) | Profile – preferred building | Juan José Ortiz | See Sprint 3 EC2 |
| Cached data with offline notice + recovery on reconnect (Sprint 3 – retained) | Campus map – restaurants and tiles | Juan José Ortiz | See Sprint 3 EC3 |

### 5d. Local Storage Strategies

| Strategy | What is stored | Where | Owner | Why |
|---|---|---|---|---|
| JSON file | Hourly wait profile of each restaurant | Best time to go | Felipe Boada | The view works offline even after restarting the app |
| SQLite (`sqflite`) | Last synced list of the student's reviews and the restaurant names | My Reviews (`MyReviewsStore`) | Juan José Ortiz | Firestore's cache does not keep the names of restaurants the student never opened and can be cleared by the system; SQLite keeps the full list available offline even after restarting the app |
| SharedPreferencesAsync (Sprint 3 – retained) | Category, walking time, budget, dietary restrictions and payment methods | Explore filters | Catalina Álvarez | Students do not need to select the same filters every time they open Explore |


### 5e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Background isolate with Isolate.run | PeakHoursRepository.fetch | Felipe Boada | Grouping the reviews by hour runs off the UI thread |
| Background isolate with `compute()` + parallel requests with `Future.wait` | `MyReviewsRepository.summarize` and `restaurantNames` | Juan José Ortiz | Sorting and computing the totals runs off the UI thread, and the missing restaurant names are requested at the same time instead of one by one |
| Background isolate with `compute()` (Sprint 3 – retained) | `FilterSuggestionService.suggest`, `BQ6AnalyticsService.aggregate`, `BQ9AnalyticsService.aggregate` | Juan José Ortiz | Processing the telemetry history runs off the UI thread |




### 5f. Caching Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| In-memory cache with a 10-minute TTL | Hourly wait profile | Felipe Boada | Opening the view again skips the Firestore request and the isolate |
| In-memory cache with a 30-minute TTL + SQLite fallback | Restaurant names in My Reviews (`MyReviewsRepository.restaurantNames`) | Juan José Ortiz | Reopening My Reviews skips the Firestore requests for names already resolved |
| Firestore cache reuse (Sprint 4) | Compare Restaurants | Catalina Álvarez | Reuses available restaurant information without issuing independent Firestore requests |
| In-memory cache with a 5-minute TTL (Sprint 3 – retained) | RestaurantRepository | Catalina Álvarez | Avoids repeated Firestore requests for the same restaurant |




### Final implementation validation – Catalina

All tests passed after integrating the Sprint 4 implementations into main.

| Tests | Passed |
|---|---|
| Existing Flutter tests | 67 |
| Micro-optimization tests | 7 |
| Compare Restaurants tests | 10 |
| BQ12 analytics tests | 10 |
| **Total** | **94** |

**Testing evidence:**
<img width="1355" height="612" alt="image" src="https://github.com/user-attachments/assets/51daf1e8-14d8-4201-a3cb-869063047405" />

# Kotlin app

# 1. Sprint 2 and Sprint 3 features

All core features from Sprint 2 (authentication, interactive campus map, proximity/budget/dietary filters, restaurant detail menus, QR scanner and reviews, BQ4, BQ6) and Sprint 3 (SQLite local database, SharedPreferences, internal JSON backup, LRU memory cache, Suggest for a Group, BQ8, BQ10, offline banner and sync queues) are preserved and operational in Sprint 4.

### Changes from Sprint 3 APK Feedback (Samuel Carrillo – PR #66)

Based on the 5 bugs identified in the Sprint 3 APK review, we implemented and verified the following fixes:

| Sprint 3 APK Bug | Root Cause | Sprint 4 Fix |
|---|---|---|
| Map shakes when clicking a pin or recenter button | Duplicate click handlers (`onclick` + Leaflet `marker.on('click')`), redundant `highlightRestaurant` call, popup `autoPan` fighting parabolic `map.flyTo` | Removed duplicate handlers, disabled popup `autoPan`, and replaced `map.flyTo` with smooth `map.stop(); map.setView(..., { animate: true, duration: 0.35 })` in `campus_map.html` and `MapScreen.kt`. |
| Name input accepts emojis | `AuthViewModel.onDisplayNameChange` only truncated length without validating characters | Added character sanitization rejecting surrogates/emojis, digits and symbols while preserving accented letters, spaces, hyphens and apostrophes + unit test in `AuthViewModelTest`. |
| Flashlight button sits under Android nav buttons | `ScanQrScreen` lacked edge-to-edge system bar insets | Added `.statusBarsPadding().navigationBarsPadding()` to `ScanQrScreen` and replaced emojis with Material `FlashOn`/`FlashOff` icons. |
| "Scan In-Store QR & Review" button sits under Android nav buttons | `RestaurantDetailScreen` `bottomBar` lacked navigation bar padding under `enableEdgeToEdge()` | Added `.navigationBarsPadding()` to the bottom CTA button in `RestaurantDetailScreen.kt`. |
| White box visible behind restaurant card in Map tab | Leaflet's default `bottomright` zoom control and attribution strip peeked behind the floating card | Removed `L.control.zoom` (pinch-to-zoom remains native) and disabled `attributionControl` in `campus_map.html`. |


# 2. Value proposition

### Original Value Proposition

- Help university students make faster and better-informed dining decisions.
- Centralize restaurant information that was previously fragmented.
- Consider students' available time, budget, location and dietary preferences.

### Final Implementation

| User need | Implemented functionality |
|---|---|
| Finding nearby restaurants | Campus map and walking distances from each building |
| Finding affordable options | Price and budget filters |
| Avoiding long lines | Waiting time labels |
| Finding suitable food | Category and dietary filters |
| Deciding with friends | Suggest for a Group |
| Checking the food before going | Menu with dishes and popular dishes |
| Rating restaurants in person | QR code reviews |
| Following my own reviews | My Reviews |
| Finding the best time to eat | Best time to go (hourly wait-time profile & recommendation) |
| Accessing information with limited connectivity | Local storage, caching and eventual connectivity |

### Revenue Model

- Aggregated analytics for restaurant partners.
- Identification of what students choose when they eat in groups (BQ14).

### Collected Data

- Sprint 2 BQ6 (Samuel): Average filter configuration time of 6.0 s across reference campus buildings (ML, RGD, Franco, SD, C, W).
- Sprint 3 BQ10 (Samuel): 75.0% of recorded student searches filtered by proximity to a specific university building rather than generic search.
- Sprint 4 BQ1 (Samuel): 20 screen-load measurements across 5 screens. `Map` had the highest average loading time (`12,684.5 ms` due to WebView map tiles), followed by `Restaurant Detail` (`2,698.6 ms`), `Best Time to Go` (`1,647.6 ms`), `Explore` (`1,642.5 ms`), and `Best Time to Go (UI)` (`607.5 ms`).

### Original Proposal vs. Final Implementation

- Help students decide faster: implemented with filters, group suggestions and wait time labels.
- Centralized restaurant information: implemented.
- Offline access to saved information: implemented.
- Business analytics: partially implemented. We have the data, but we need more users.
- Commercial validation of the revenue model: not established.

### Karin – My Reviews

Before this sprint, a student could send a review with the QR code, but after that the review was gone. There was no place to see it again, and without internet the student did not know if it was really sent. My Reviews shows all the reviews of the student with their status ("Sent" or "Waiting for internet"). This supports the value proposition because the reviews are the base of the ratings that other students use to decide where to eat. If students trust that their reviews arrive, even with bad internet on campus, they keep writing them.

### Karin – BQ14

BQ14 checks if "Suggest for a Group" really helps students decide, and which wait time and rating the chosen restaurants have. This supports the value proposition (faster decisions) and the revenue model, because it shows what students prefer when they go in groups, which is useful aggregated information for restaurant partners. 

### Samuel – Best time to go

Mirroring the Flutter view, **Best time to go** directly delivers on the core value proposition of helping students avoid long lines during short 15-minute breaks between lectures. By aggregating real student wait-time reports by hour of day and highlighting the quietest upcoming slot—even offline from cached JSON profiles—students can plan when to eat instead of walking to congested places.

### Samuel – BQ1

BQ1 measures real screen loading latency across every view in the app (`samuel_bq1_screen_load`). Identifying that `Map` (`12,684.5 ms`) and `Restaurant Detail` (`2,698.6 ms`) have the highest load times directly guides engineering effort toward caching and micro-optimizations where students experience the most friction, keeping the app fast enough to uphold the value proposition.

# 3. Micro-optimization

### Karin – Reading favorites outside the main thread in RestaurantViewModel

**Problem:** When the app starts, `RestaurantViewModel` reads the favorites from SharedPreferences in its constructor, on the main thread. The app reads the disk while it draws the first screen, and on slow phones this can freeze the app for a moment. StrictMode (enabled in debug in `UniandesFoodApp`) showed it as a `DiskReadViolation`.

**Before:**

```kotlin
private val _favorites = MutableStateFlow<Set<String>>(
    LocalStore.getFavorites() ?: setOf("el_toro_rgd", "one_burrito_ml")
)
```

**After:**

```kotlin
private val _favorites = MutableStateFlow<Set<String>>(emptySet())

init {
    viewModelScope.launch {
        val saved = withContext(Dispatchers.IO) {
            LocalStore.getFavorites()
        }
        _favorites.value = saved ?: setOf("el_toro_rgd", "one_burrito_ml")
    }
}
```

**Strategy:** The favorites start empty and are read in a coroutine with `Dispatchers.IO`. When the read finishes, the screen shows them. The main thread does not touch the disk anymore.

**Profiling:** Android Studio Profiler → Find CPU Hotspots (Java/Kotlin Method Recording), started from process start, method `LocalStore.getFavorites`. StrictMode logs in Logcat.

| Metric | Before | After |
|---|---|---|
| Thread where `getFavorites` runs | main | DefaultDispatcher-worker |
| StrictMode `DiskReadViolation` from `getFavorites` | Yes | No |

**Justification:** Reading the disk on the main thread is a common cause of a slow app start. Now the first screen is drawn without waiting for SharedPreferences. The read still takes time, but it happens on a background thread, so the main thread is free.

**Testing:** Favorites were added and removed, the app was closed and opened again, and the favorites stayed the same. Unit tests passed.

---

### Samuel – Single-pass primitive array aggregation in `PeakHoursRepository` and memoized filtering in `RestaurantRepository`

**Problem:**
1. In `PeakHoursRepository.aggregateReports`, the initial implementation scanned the full list of wait-time reports **24 separate times** (`(0..23).mapNotNull { hour -> reports.filter { it.hour == hour } }`), allocating 24 temporary `ArrayList<WaitTimeReport>` objects, up to 24 boxed `ArrayList<Double>` lists (`java.lang.Double` autoboxing), and an additional `upcoming` filtered list + comparator object.
2. In `RestaurantRepository.filterRestaurants`, every invocation re-filtered and re-sorted `_restaurantsFlow.value` even when the criteria and source list were unchanged, and performed repeated `HashMap` lookups on `walkDistancesFromBuilding[selectedBuilding]` inside the `O(N log N)` comparator.

**Before (`PeakHoursRepository.aggregateReports`):**

```kotlin
val slots = (0..23).mapNotNull { hour ->
    val hourReports = reports.filter { it.hour == hour }
    if (hourReports.isEmpty()) null else {
        val avgWait = hourReports.map { it.waitMinutes }.average()
        val over15 = hourReports.count { it.waitMinutes > 15.0 }
        HourlyWaitSlot(hour, avgWait, hourReports.size, over15)
    }
}
val upcoming = slots.filter { it.hour >= currentHour }
val candidates = if (upcoming.isNotEmpty()) upcoming else slots
val best = candidates.minWithOrNull(compareBy<HourlyWaitSlot> { it.averageWaitMinutes }.thenBy { it.hour })
```

**After (`PeakHoursRepository.aggregateReports`):**

```kotlin
val sumByHour = DoubleArray(24)
val countByHour = IntArray(24)
val over15ByHour = IntArray(24)

for (i in 0 until reports.size) {
    val report = reports[i]
    val hour = report.hour
    if (hour in 0..23) {
        val wait = report.waitMinutes
        sumByHour[hour] += wait
        countByHour[hour]++
        if (wait > 15.0) over15ByHour[hour]++
    }
}
// Single loop 0..23 builds slots and tracks bestUpcomingHour / bestAnyHour with zero intermediate lists
```

And in `RestaurantRepository.filterRestaurants`, we memoized `(lastFilterCriteria, lastFilterSource, lastFilteredResult)` for `O(1)` repeated lookups and cached each restaurant's walk distance once in a pre-sized `ArrayList<Pair<Restaurant, Int>>` before sorting.

**Strategy:** Replace `O(24 * N)` multi-pass functional collection chains and boxed `Double` allocations with a single `O(N)` pass over three fixed-size primitive arrays (`DoubleArray(24)`, `IntArray(24)`, `IntArray(24)` — 384 bytes total, zero GC pressure), wrapped in `android.os.Trace.beginSection("PeakHours.aggregateOptimized")` for Android Studio Profiler visibility.

**Profiling:**
1. **3-run benchmark (`MicroOptimizationBenchmarkTest`, 5,000 wait-time reports, 100 iterations per run):**

| Run | Before (24-pass collections) | After (single-pass primitive arrays) | Improvement |
|---|---|---|---|
| 1 | 1,927 µs | 424 µs | -78.0% |
| 2 | 1,132 µs | 175 µs | -84.5% |
| 3 | 492 µs | 37 µs | -92.5% |
| **Average** | **1,183.7 µs** | **212.0 µs** | **-82.1% (5.6× faster)** |

```text
MICRO_OPT_BENCHMARK | Before (us): 1927, 1132, 492 (avg=1183.7 us)
MICRO_OPT_BENCHMARK | After  (us): 424, 175, 37 (avg=212.0 us)
```

2. **Android Studio Profiler (`Capture System Activities – System Trace → Top Down`):**
   * Confirms `PeakHours.aggregateOptimized` executes off the main thread on `DefaultDispatcher` (`Dispatchers.Default`) taking only **895 µs (0.02% CPU)** with zero main-thread jank after load.

<img width="1000" alt="Android Studio Profiler Top Down - PeakHours.aggregateOptimized" src="https://github.com/user-attachments/assets/11f190b1-9007-47fb-837c-8585ffcf53b6" />

**Justification:** Eliminating intermediate list allocations and `Double` autoboxing reduces both CPU time (-82.1%) and garbage-collection pauses on budget Android devices, while memoizing `filterRestaurants` prevents redundant work during Compose recompositions.

**Evidence:** [PR #58 – Micro-optimization and Profiling](https://github.com/Moviles-GN44/Kotlin-app/pull/58) (`MicroOptimizationBenchmarkTest` passed and verified exact output equivalence).

# 4. New views

### Karin – My Reviews

- Opened from the My Reviews button in Profile.
- Shows the total of reviews, the average rating and the pending reviews.
- Shows each review with restaurant, rating, comment, date and status.
- If the student has no reviews, it explains how to write one with the QR code.

| Profile | Reviews | Offline |
|---|---|---|
| <img width="287" height="595" alt="image" src="https://github.com/user-attachments/assets/1f689d3e-44c0-4bbe-be84-4dd9a810367d" /> | <img width="265" height="553" alt="image" src="https://github.com/user-attachments/assets/a5a7f73d-8785-4624-98bf-12c378ce0932" /> | <img width="268" height="572" alt="image" src="https://github.com/user-attachments/assets/831b9ed7-ed27-4a1c-bbbc-8213422bc97f" /> |

**Design justification:**

- Summary cards at the top, so the student sees the important numbers first.
- Colored status label, so pending reviews are easy to see.
- Same colors, cards and typography as the rest of the app.
- Empty state with a clear message, so the screen is never blank.

**Architecture:**

| Component | Responsibility |
|---|---|
| MyReviewsStore | Saves and reads the reviews in SQLite and keeps the memory cache |
| MyReviewsViewModel | Loads the reviews in the background and reloads them when the internet comes back |
| MyReviewsScreen | Shows the summary and the list of reviews |
| ReviewViewModel | Saves every new review and marks it as sent when the offline queue sends it |
| ProfileScreen | Provides access to the view |

---

### Samuel – Best time to go (Mirror of Flutter view)

- Opened from the **Best time to go** button inside `RestaurantDetailScreen`.
- Recommends the quietest upcoming hour from the current time onward with a highlighted hero card (`Live` / `Cached` badge).
- Displays a color-coded hourly wait-time breakdown (`< 5–7 min` green, `8–15 min` amber, `> 15 min` red) with report counts, `NOW` indicator, and `BEST` highlight.
- Handles restaurants without wait-time reports cleanly with an informative empty state.
- Parses real wait-time reviews from the shared Cloud Firestore `reviews` collection across both Flutter (`under5`, `fiveTo15`, `over15`, `createdAt`) and Kotlin (`timestamp`).


| Best time to go (Live) | Offline (Cached) | No reports |
|---|---|---|
| <img width="265" alt="Best time to go Live" src="https://github.com/user-attachments/assets/5a5a6373-ec21-4bdc-9be5-8030a3fb66e5" /> | <img width="265" alt="Best time to go Offline" src="https://github.com/user-attachments/assets/77ef33fa-0b4b-4921-8acd-b7571ec7b080" /> | <img width="265" alt="Best time to go Empty" src="https://github.com/user-attachments/assets/9d05cd86-0875-4682-a29f-3aee7fa1d804" /> |


**Design justification:**

- Mirror parity with the Flutter app (`Best time to go` accessible from restaurant detail).
- High-contrast Uniandes Food Material 3 cards readable in both light and dark modes.
- Stable `LazyColumn` item keys (`key = { it.hour }`) to prevent unnecessary recompositions.
- Clear traffic-light bars and badges (`NOW`, `BEST`, `Live` / `Cached`) for rapid scanning between classes.

**Architecture:**

| Component | Responsibility |
|---|---|
| `HourlyWaitProfile` / `HourlyWaitSlot` | Models hourly wait statistics, color bands, and recommended hour |
| `PeakHoursRepository` | Fetches Firestore `reviews` on `Dispatchers.IO`, aggregates on `Dispatchers.Default`, manages 10-min `LruCache` (L1) and `FileStore` JSON cache (L2) |
| `PeakHoursViewModel` | Exposes `StateFlow<PeakHoursUiState>`, logs `best_time_viewed` & BQ1 load time, and auto-reloads when `ConnectivityHelper.isOnlineFlow` reconnects |
| `BestTimeToGoScreen` | Renders offline notice, hero recommendation card, hourly bars, and empty state |
| `RestaurantDetailScreen` | Provides the **Best time to go** navigation entry point |

**Eventual Connectivity Scenario (Samuel – EC: Opening Best time to go offline):**
- **Online:** Fetches live reports from Firestore, updates L1 `LruCache` (10-min TTL) and persists L2 JSON file (`best_time_profile_<id>.json`).
- **Offline (previously loaded):** Serves saved profile from memory/disk with the notice `"Offline · the wait times may be outdated"` and `Cached` badge.
- **Offline (never loaded):** Displays `"Offline · connect once to load the wait time reports"` instead of crashing or hanging.
- **Back online:** `PeakHoursViewModel` observes `ConnectivityHelper.isOnlineFlow` and automatically reloads live data, removing the offline notice.

**Evidence & Testing:** [PR #56 – Best time to go](https://github.com/Moviles-GN44/Kotlin-app/pull/56). 5 unit tests in `PeakHoursRepositoryTest` passed (hourly grouping, quietest upcoming hour, offline JSON fallback, offline never-loaded state, and 10-minute `LruCache` TTL expiration).


# 5. Sprint 4 Deliverable

### 5a. Features

| Feature | Owner | Sprint | Strategies |
|---|---|---|---|
| QR review flow: QR scanner with real camera and runtime permission, review saved to Cloud Firestore, dish-photo and QR telemetry (BQ4), and "Popular with students" label | Karin Guerrero | Sprint 2 | Asynchronous processing, Caching |
| Suggest for a Group: recommends the top 3 restaurants for a group based on size, budget, dietary restrictions and wait time (BQ8 | Karin Guerrero | Sprint 3 | Multi-threading (Dispatchers.Default), Main + I/O Dispatchers |
| My Reviews: history of the reviews written by the student, with offline status | Karin Guerrero | Sprint 4 | Multi-threading, Local Storage, Caching, Eventual connectivity |
| Interactive Campus Map, proximity/budget/dietary filters, and filter-duration telemetry (BQ6) | Samuel Carrillo | Sprint 2 | MVVM, Reactive StateFlow, Firestore telemetry |
| Offline-resilient catalog, SQLite DB (`uniandes_food.db`), `LruCache(20)`, `ConnectivityObserver`, and building-vs-generic telemetry (BQ10) | Samuel Carrillo | Sprint 3 | Local Storage (SQLite, SharedPreferences, JSON backup), Caching (L1/L2), Multi-threading (`Dispatchers.IO`), Eventual Connectivity |
| **Best time to go**: hourly wait profile & quietest-hour recommendation (mirror of Flutter) | Samuel Carrillo | Sprint 4 | Multi-threading (`Dispatchers.IO` + `Dispatchers.Default`), Local Storage (JSON file), Caching (`LruCache` 10-min TTL), Eventual Connectivity (auto-reload) |
| **Screen loading time telemetry (BQ1)** & unified dashboard chart | Samuel Carrillo | Sprint 4 | Asynchronous Firestore telemetry (`samuel_bq1_screen_load`) + unified dashboard integration |
| **Micro-optimizations** (`PeakHoursRepository` primitive arrays + `RestaurantRepository` memoization) & 5 Sprint 3 APK bug fixes | Samuel Carrillo | Sprint 4 | CPU & memory micro-optimization (`-82.1%` aggregation time), profiling traces, edge-to-edge UI fixes |

### 5b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ14** – After using "Suggest for a Group", what percentage of students open one of the suggested restaurants, and which wait time and rating do the chosen restaurants have? | Type 5 (2 + 3) | Karin Guerrero | Kotlin | Shows if the group suggestions are really used and what students prefer when they choose, so we can improve the order of the suggestions. |
| **BQ1** – Which screens or features of Uniandes Food have the highest average loading time during use? | Type 1 | Samuel Carrillo | Kotlin | Identifies performance bottlenecks across views (such as WebView map loading vs. cached screens) to prioritize caching and micro-optimizations for students with limited time. |

#### Why we changed BQ14

The original BQ14 from Sprint 1 was: *How does dish photo loading latency (Type 1) affect the percentage of students who inspect photo menus before deciding (Type 2), and how does this correlate with overall profile view engagement across different food categories (Type 3)?*

It was not a good idea to do it in Kotlin. The Kotlin app does not load real dish photos from the internet (it shows a placeholder icon and there is no image loading library), so there is no photo loading time to measure. Any number would be fake.

We replaced it with a new Type 5 question. We kept 14 BQs in total and 2 Type 5 questions, like the Sprint 1 rules ask. Type 5 means a combination of two or more types:

- **Type 3:** checks if a feature ("Suggest for a Group") is really used.
- **Type 2:** shows which wait time and rating students prefer, to improve their experience.

#### Karin – BQ14

| Event / Source | When | Params |
|---|---|---|
| karin_bq_group_suggestion (Sprint 3) | A student asks for group suggestions | group_size, results_count, building, session_id |
| karin_bq14_group_suggestion_chosen | A student opens one of the suggested restaurants | restaurant_id, position, wait_time, rating, group_size, session_id |

#### Samuel – BQ1: Highest Average Screen Loading Time (Type 1)

| Event / Source | When | Params |
|---|---|---|
| `samuel_bq1_screen_load` | Every time a student navigates to a screen (measured until first rendered frame via `withFrameNanos`) or when `Best time to go` finishes loading data | `bq_author`, `screen_name`, `load_time_ms`, `from_cache`, `session_id` |

**Collection flow:**

`MainActivity / PeakHoursViewModel -> RestaurantViewModel -> AnalyticsRepository -> Cloud Firestore (telemetry_events) -> Unified Analytics Dashboard`

**Processing:** The unified analytics dashboard (`analytics/dashboard.py` & `analytics_pipeline/app.py`) reads `samuel_bq1_screen_load` events from Firestore, groups `load_time_ms` by `screen_name`, computes the average per screen sorted slowest-first, and compares cached vs. live load averages.

**Results:** From **20 live measurements**, `Map` had the highest average loading time (**12,684.5 ms**) due to WebView tile rendering, followed by `Restaurant Detail` (**2,698.6 ms**), `Best Time to Go` (**1,647.6 ms**), `Explore` (**1,642.5 ms**), and `Best Time to Go (UI)` (**607.5 ms**). This validates prioritizing caching and lightweight rendering on map and detail views.

**Dashboard evidence:**

<img width="1000" alt="BQ1 Unified Analytics Dashboard - Screen Load Times" src="https://github.com/user-attachments/assets/553aa924-70d9-4bda-90de-f772dbc92911" />

**Evidence:** [PR #57 – BQ1 Telemetry & Dashboard](https://github.com/Moviles-GN44/Kotlin-app/pull/57) and unified dashboard branch `feature/bq1-dashboard` in `Flutter-app`.

### 5c. Eventual Connectivity Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Saved review + status label + automatic update | My Reviews | Karin Guerrero | Internet on campus is not always stable. Every review is saved on the phone; without internet it shows "Waiting for internet" and changes to "Sent" by itself when the connection comes back, so the student never loses a review and knows what happened with it |
| Offline analytics queue (Sprint 3 – retained) | BQ14 events | Karin Guerrero | Events created without internet are saved and sent later, so the BQ data is not lost |
| Saved hourly JSON profile + offline notice + automatic reload on reconnect | Best time to go (`PeakHoursRepository` & `PeakHoursViewModel`) | Samuel Carrillo | Students can check wait-time charts in campus basements with clear freshness notices, and live data refreshes automatically when connectivity returns |
| Offline analytics queue (Sprint 3 – retained) | BQ1 events (`samuel_bq1_screen_load`) | Samuel Carrillo | Screen-load metrics recorded offline are queued locally and flushed to Firestore on reconnect |

### 5d. Local Storage Strategies

| Strategy | What is stored | Where | Owner | Why |
|---|---|---|---|---|
| SQLite database (my_reviews.db) | Reviews written by the student: restaurant, rating, comment, date and status | My Reviews | Karin Guerrero | The history works offline and stays after closing the app. SQLite fits because the data is a list of records that we sort by date and update by id |
| Atomic internal JSON file (`best_time_profile_<id>.json` via `FileStore`) | Aggregated hourly wait-time slots and recommended hour per restaurant | Best time to go (`PeakHoursRepository`) | Samuel Carrillo | Keeps wait-time charts available offline even after process restarts, using atomic temp-file rename to prevent corruption |
| SQLite (`uniandes_food.db`) + SharedPreferences (Sprint 3 – retained) | Restaurant catalog, offline sync queue, and last selected building | `LocalDatabaseManager` | Samuel Carrillo | Relational persistence for campus dining catalog and user preferences |

### 5e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Coroutines with Dispatchers.IO | MyReviewsViewModel.load and ReviewViewModel.saveInMyReviews | Karin Guerrero | Reading and writing SQLite does not block the UI thread |
| Coroutines with Dispatchers.IO (micro-optimization) | RestaurantViewModel favorites | Karin Guerrero | Reading SharedPreferences at app start does not block the first screen |
| Coroutines with `Dispatchers.IO` | `PeakHoursRepository` (Firestore queries & `FileStore` JSON read/write) | Samuel Carrillo | Keeps network and disk I/O strictly off the main thread (zero StrictMode violations) |
| Coroutines with `Dispatchers.Default` | `PeakHoursRepository.aggregateReports` | Samuel Carrillo | Runs CPU-bound hourly aggregation and quietest-hour selection on worker threads (`DefaultDispatcher`, verified in Profiler) |
| `viewModelScope.launch` (Main) | `PeakHoursViewModel` | Samuel Carrillo | Collects `ConnectivityHelper.isOnlineFlow` and updates Compose `StateFlow` safely within lifecycle bounds |

### 5f. Caching Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| In-memory cache of the review list | MyReviewsStore | Karin Guerrero | Opening My Reviews again does not read SQLite again. The cache is cleared when a review is saved or sent, so the list is never old |
| `androidx.collection.LruCache<String, CachedPeakProfile>(16)` with 10-minute TTL | `PeakHoursRepository` (Best time to go) | Samuel Carrillo | Reopening Best time to go within 10 minutes skips both Firestore network calls and hourly aggregation (`O(1)` RAM hit) |
| Memoized filter cache + `LruCache(20)` (Sprint 3/4) | `RestaurantRepository` | Samuel Carrillo | Avoids redundant filtering/sorting during Compose recompositions and serves recent restaurant lookups in `O(1)` |


# Ethics Video

[Watch Sprint 4 Ethics Video on YouTube](https://youtu.be/WSWa9i_Nlrs)