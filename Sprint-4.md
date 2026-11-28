# Flutter app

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

### Revenue Model

- Aggregated analytics for restaurant partners.
- Identification of student preferences and dining patterns.
- Identification of gaps between demand and restaurant coverage through BQ12.

### Collected Data

- Sprint 3 BQ7: 75 feature interactions from 2 users. The QR scanner was the least-used functionality (5.3%).
- Sprint 4 BQ11: 19 waiting-time reports, identifying 13:00 and 19:00 as potential hours for suggesting alternatives.
- Sprint 4 BQ12: 21 recorded searches and 7 registered restaurants. Vegan options showed the largest positive demand gap (+4.8 percentage points).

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

⚠️ Flutter DevTools profiling evidence.


### ⚠️ Juan José – Micro-optimization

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
| ⚠️ Compare Restaurants button | ⚠️ Restaurant selectors | ⚠️ Completed comparison |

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

⚠️ Physical device validation.

### ⚠️ Juan José – New view

# 4. Eventual connectivity scenarios

### Felipe – EC8: Opening Best time to go offline

**Scenario:** The student opens Best time to go with no connection, or loses it while the view is open.

**Strategy – Saved profile + offline label + automatic reload:** The view shows the profile saved on the phone and marks it as offline. It listens to the network state with connectivity_plus and reloads by itself when the connection is back.

**App behavior:**
1. Offline, the view shows the saved chart with **"Offline · the wait times may be outdated"**.
2. If the restaurant was never loaded with internet, it shows **"Offline · connect once to load the wait time reports"**.
3. When the connection is back, the data reloads and the notices disappear.

**Why:** Saved data is better than an empty screen, but wait times change quickly, so the student must know they may be outdated.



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

⚠️ Physical device testing.

| Online | Offline | Back online |
|---|---|---|
| ⚠️ Normal comparison | ⚠️ Comparison with cached data warning | ⚠️ Updated comparison after reconnection |
### ⚠️ Juan José – EC

# 5. Sprint 4 Deliverable

### 5a. Features

| Feature | Owner | Sprint 4 strategies |
|---|---|---|
| Best time to go: wait time per hour | Felipe Boada | Multi-threading, Caching, Local Storage, Eventual connectivity |
| Compare Restaurants: side-by-side restaurant comparison | Catalina Álvarez | Eventual Connectivity, Firestore cache reuse |
| ⚠️ | Juan José Ortiz | ⚠️ |

### 5b. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ11** – At which times of the day should the app suggest alternative restaurants to students so that demand is distributed and fewer students arrive at places with long lines or unavailable items? | Type 4 | Felipe Boada | Flutter | Shows at which hours restaurants get congested, so the app knows when to suggest alternatives and spread the demand. |
| **BQ12** – Which food categories and dietary preferences are most demanded by students but least covered by the restaurants currently registered in the app? | Type 4 | Catalina Álvarez | Flutter | Identifies gaps between student preferences and restaurant offerings to support business decisions. ⚠️ |
| ⚠️ | ⚠️ | Juan José Ortiz | Flutter | ⚠️ |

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

⚠️ Pull request.
**Validation:** The dashboard was executed using real Firestore data. All 10 automated BQ12 tests passed.

#### ⚠️ Juan José – BQ

### 5c. Eventual Connectivity Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Saved profile + offline label + automatic reload | Best time to go | Felipe Boada | See EC8 |
| Cached data + visible status + automatic updates | Compare Restaurants | Catalina Álvarez | Students can compare previously loaded restaurant information without an active connection. See EC9 |
| ⚠️ | ⚠️ | Juan José Ortiz | ⚠️ |

### 5d. Local Storage Strategies

| Strategy | What is stored | Where | Owner | Why |
|---|---|---|---|---|
| JSON file | Hourly wait profile of each restaurant | Best time to go | Felipe Boada | The view works offline even after restarting the app |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| SharedPreferencesAsync (Sprint 3 – retained) | Category, walking time, budget, dietary restrictions and payment methods | Explore filters | Catalina Álvarez | Students do not need to select the same filters every time they open Explore |


### 5e. Multi-threading Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| Background isolate with Isolate.run | PeakHoursRepository.fetch | Felipe Boada | Grouping the reviews by hour runs off the UI thread |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ |


### 5f. Caching Strategies

| Strategy | Where | Owner | Why |
|---|---|---|---|
| In-memory cache with a 10-minute TTL | Hourly wait profile | Felipe Boada | Opening the view again skips the Firestore request and the isolate |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| Firestore cache reuse (Sprint 4) | Compare Restaurants | Catalina Álvarez | Reuses available restaurant information without issuing independent Firestore requests |
| In-memory cache with a 5-minute TTL (Sprint 3 – retained) | RestaurantRepository | Catalina Álvarez | Avoids repeated Firestore requests for the same restaurant |



# Kotlin app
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


⚠️

# Ethics Video

⚠️