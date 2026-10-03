# Sprint 2 – App Implementation

## 1. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ5** – What is the completion rate of users scanning a QR code at a physical location to leave a review versus users searching manually to leave a review? | Type 2 | Felipe Boada | Flutter | Shows whether scanning the QR helps or hurts users finishing a review, since QR reviews are the most reliable data. |
| **BQ3** – Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences? | Type 2 | Catalina Álvarez | Flutter | Helps identify which information students consult the most when comparing dining options, so the app can understand which criteria are more relevant during the decision process. |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |


## 2. Analytics Pipeline

The analytics pipeline connects user interactions in the Flutter application with the Business Questions defined for Sprint 2.

The general process is:

`User interaction → Event generation → Cloud Firestore → Processing → Aggregation → Business Question result`

### Analytics Pipeline Diagram

```mermaid
flowchart TD
    A[Student uses the Flutter app] --> B{User interaction}

    B --> C[BQ3 - Restaurant comparison]
    B --> D[BQ5 - Review flow]

    C --> E[TelemetryService]
    E --> F[restaurant_comparison_criterion]
    F --> G[(Cloud Firestore - telemetry_events)]

    G --> H[BQ3AnalyticsService]
    H --> I[Filter BQ3 comparison events]
    I --> J[Group by criterion]

    J --> K1[Price]
    J --> K2[Distance]
    J --> K3[Waiting time]
    J --> K4[Menu]
    J --> K5[Dietary preferences]

    K1 --> L[Count interactions]
    K2 --> L
    K3 --> L
    K4 --> L
    K5 --> L

    L --> M[Calculate counts and percentages]
    M --> N[Identify most consulted criterion]
    N --> O[BQ3 result]

    D --> P[Review telemetry events]
    P --> G
    G --> Q[Review funnel analysis]
    Q --> R[Compare QR vs manual completion]
    R --> S[BQ5 result]
```


### BQ5 events

| Event | When | Params |
|---|---|---|
| review_flow_started | Scanner opens | – |
| review_method_selected | Valid QR scanned or restaurant picked manually | method: qr or manual |
| review_published | Review saved | method, verified |

BQ5 uses events from the review flow to identify whether the user followed the QR or manual path and whether the review was eventually published.

These events can be used to compare completion between the two methods.


### BQ3 events

BQ3 tracks interactions with information used by students while comparing restaurants.

These interactions are sent from the Flutter app to `TelemetryService` and stored in Cloud Firestore.

**Collection flow:**

`User interaction → View / HomeViewModel → TelemetryService → Cloud Firestore (telemetry_events)`

| Event | When | Params |
|---|---|---|
| restaurant_comparison_criterion | User checks the distance/location of a restaurant | criterion: distance, restaurantId |
| restaurant_comparison_criterion | User opens or consults the restaurant menu | criterion: menu, restaurantId |
| restaurant_comparison_criterion | User interacts with the alternative shown because of a high waiting-time context | criterion: waiting_time, restaurantId |
| restaurant_comparison_criterion | User consults restaurant menu information where prices are displayed | criterion: price, restaurantId |
| restaurant_comparison_criterion | User consults restaurant menu information where dietary tags are displayed | criterion: dietary_preferences, restaurantId |

The events are stored in the `telemetry_events` collection.

When an authenticated user is available, the user's UID can also be included in the telemetry event.


### BQ3 Analytics Processing

The BQ3 pipeline does not stop after collecting the telemetry events.

`BQ3AnalyticsService` processes the stored information to obtain results for the Business Question.

**Processing flow:**

`telemetry_events → Filter BQ3 events → Group by criterion → Count interactions → Calculate percentages → Identify most consulted criterion`

The service considers the five BQ3 criteria:

- Price
- Distance
- Waiting time
- Menu availability
- Dietary preferences

`BQ3AnalyticsService` reads events where:

`eventName = restaurant_comparison_criterion`

It then reads the `criterion` stored inside the event parameters and counts the interactions corresponding to each of the five supported criteria.

The service provides:

- Interaction count for each criterion.
- Total number of comparison interactions.
- Percentage represented by each criterion.
- Most consulted criterion.

Unknown criteria are ignored.

This transforms the collected telemetry into aggregated information that can be used to answer BQ3.

The interaction frequency is used as an indicator of which information students consult the most during the restaurant comparison process. It does not by itself prove that a criterion was the final reason for choosing a restaurant.


## 3. Architectural Design

### 3.1 Architecture

⚠️ **Group architecture diagram and rationale pending.**

#### Catalina – MVVM Contribution

Catalina contributed to the MVVM architecture through the restaurant comparison and recommendation flow.

**Flow:**

`HomeScreen → HomeViewModel → RestaurantRepository / TelemetryService → Data and external services`

`HomeViewModel` manages the selected restaurant, waiting-time context, alternative recommendation and BQ3 telemetry.

Restaurant data and recommendations are delegated to `RestaurantRepository`, while analytics events are delegated to `TelemetryService`.

This keeps UI responsibilities separated from state management, recommendation logic and external data access.


### 3.2 Architecture Design

⚠️ **Group architecture design diagram and rationale pending.**


### 3.3 Design Patterns

| Category | Pattern | Where | Responsible | Why |
|---|---|---|---|---|
| Creational | **Singleton** | AuthRepository.instance | Felipe | The app has exactly one user session and one instance with a global access point. |
| Structural | Adapter | AuthRepository and ReviewRepository | Felipe | Firebase returns its own types and the repositories convert them into the app's types, so ViewModels can work with the data. |
| Behavioral | Observer | ChangeNotifier + ListenableBuilder and authStateChanges() stream | Felipe | Views subscribe to ViewModels and redraw when notified and AuthViewModel observes the session to react to sign-in and sign-out. |
| Behavioral | **Strategy** | RestaurantRecommendationStrategy + FasterRestaurantStrategy + SmartRestaurantStrategy | Catalina | The recommendation algorithm is encapsulated behind a common strategy interface. The repository can use different recommendation algorithms without changing the UI or repository flow. SmartRestaurantStrategy ranks alternatives using waiting time, distance, rating and average menu price. |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |


### 3.4 Architectural Tactics

| Quality attribute | Tactic | Where | Responsible |
|---|---|---|---|
| Availability | Failover to local storage | Reviews published without connection are stored by Firestore on the device and synced when the connection returns | Felipe |
| Performance | Caching | The local cache answers review reads when offline | Felipe |
| Performance | Asynchronous processing | Firebase calls and telemetry run asynchronously | Felipe |
| Security | Authentication | Only @uniandes.edu.co accounts can publish reviews | Felipe |
| Security | Input validation | QR payload must be an existing restaurant | Felipe |
| Maintainability | Modularization | Features split into View / ViewModel / Repository layers | Felipe |
| Maintainability | Separation of concerns | BQ3 interaction handling is separated between the View, HomeViewModel and TelemetryService instead of placing analytics logic directly in the UI | Catalina |
| Performance | Asynchronous processing | BQ3 telemetry events are sent asynchronously to Firestore without placing the database operation directly in the UI | Catalina |
| Maintainability | Strategy-based recommendation | Restaurant recommendation algorithms are separated from the repository through RestaurantRecommendationStrategy | Catalina |
| Maintainability | Analytics separation | BQ3 aggregation is handled by BQ3AnalyticsService instead of mixing analytics processing with telemetry collection or UI logic | Catalina |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ |


## 4. Implemented Features

### 4.1 Felipe

| Item | Feature |
|---|---|
| a. Sensor | QR scanner with real camera and flashlight to verify the visit |
| b. Type 2 BQ | QR vs manual review funnel (BQ5) |
| c. Context aware | Ambient light sensor suggests the flashlight under 15 lux |
| d. Smart | Wait time estimated from student reviews |
| e. Authentication | Firebase email login/sign-up (@uniandes.edu.co), guest mode |
| f. External service | Reviews saved to and read from Cloud Firestore |


### 4.2 Catalina

| Item | Feature |
|---|---|
| a. Sensor | Camera access for adding a dish photo to a restaurant review, including photo selection, preview and removal before publishing |
| b. Type 2 BQ | BQ3 comparison analytics to collect and aggregate the information students consult when comparing dining options |
| c. Context aware | Detects a high waiting-time context using current/reported waiting information and offers the user a restaurant alternative |
| d. Smart | Ranks restaurant alternatives using waiting time, walking distance, rating and average menu price |
| e. Authentication | Associates BQ3 comparison telemetry with the currently authenticated user's UID |
| f. External service | Sends BQ3 comparison telemetry to the `telemetry_events` collection in Cloud Firestore |


#### Catalina – BQ3

**BQ3:** Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences?

The implementation covers both the collection and processing sides of the BQ3 analytics pipeline.

The five comparison criteria covered are:

- Price
- Distance
- Estimated waiting time
- Menu availability
- Dietary preferences

When a comparison interaction occurs, the app records a `restaurant_comparison_criterion` event through `TelemetryService`.

The events are stored in the `telemetry_events` collection in Firestore.

`BQ3AnalyticsService` then processes these events by grouping them according to their comparison criterion.

For every criterion, the service can obtain:

- Number of interactions.
- Percentage of total comparison interactions.

It also calculates:

- Total comparison interactions.
- Most consulted criterion.

When an authenticated user is available, the user's UID can also be associated with the telemetry event.

This provides the processing required to transform the BQ3 telemetry into aggregated results.


#### Catalina – Sensor

The review flow includes access to the device camera so the user can take a photo of a dish when creating a restaurant review.

The user can:

- Take a photo using the device camera.
- Select a photo from the gallery.
- Preview the selected photo before publishing.
- Remove or replace the selected photo.
- Continue publishing the review without a photo if the selection is cancelled.

This functionality was integrated into the existing `WriteReviewScreen` without changing the general review flow.


#### Catalina – Context-Aware Feature

The app uses the current waiting-time context of the selected restaurant to decide whether an alternative should be shown.

Recent student-reported waiting information is used when available. If there is no recent reported information, the restaurant's default waiting information is used as a fallback.

When the current waiting-time context is high (`WaitTime.over15`), the app makes an alternative restaurant available to the user.

If the waiting-time context is not high, the alternative is not shown.

This makes the recommendation dependent on the user's current restaurant context instead of displaying the same recommendation at all times.


#### Catalina – Smart Feature

The alternative restaurant is selected using multiple criteria instead of only one.

The recommendation considers:

- Waiting time: 40%
- Walking distance: 25%
- Rating: 20%
- Average menu price: 15%

The currently selected restaurant and closed restaurants are excluded from the alternatives.

The smart recommendation is implemented through `SmartRestaurantStrategy`, which implements the common `RestaurantRecommendationStrategy` interface.

`RestaurantRepository` uses the recommendation strategy instead of implementing the ranking algorithm directly.

This connects the smart feature with the Strategy design pattern while keeping the recommendation algorithm separated from the UI and repository flow.


#### Catalina – Authentication

BQ3 telemetry can be associated with the currently authenticated user.

The existing authentication flow provides access to the current user's UID. This value is injected into `HomeViewModel` through `authenticatedUserId`.

When a BQ3 interaction is recorded, `HomeViewModel` passes the current UID to `TelemetryService`, which can include it in the telemetry event.

No new authentication flow was created. The implementation uses the existing authentication system and integrates it with BQ3 analytics.


#### Catalina – External Service

BQ3 uses Cloud Firestore as an external backend service.

Comparison interactions are sent through `TelemetryService` and stored as documents in the `telemetry_events` collection.

Each comparison event contains information such as:

- Event ID
- Event name
- Timestamp
- Platform
- Comparison criterion
- Restaurant ID
- Authenticated user ID when available

The collection flow is:

`User interaction → View / HomeViewModel → TelemetryService → Cloud Firestore`

The processing flow is:

`Cloud Firestore → BQ3AnalyticsService → Aggregation → BQ3 result`

⚠️ Firestore persistence could not yet be verified from the Flutter Web environment because the shared Firebase project does not currently include the Firebase Web configuration in the repository.


#### Catalina – Analytics Contribution

Catalina implemented the collection and processing flow for BQ3.

`TelemetryService` is responsible for recording the comparison interactions in Firestore.

`BQ3AnalyticsService` is responsible for reading and aggregating the comparison events.

The analytics flow is:

`Interaction → TelemetryService → telemetry_events → BQ3AnalyticsService → counts and percentages → BQ3 result`

The analytics service recognizes:

- `price`
- `distance`
- `waiting_time`
- `menu`
- `dietary_preferences`

It calculates the interaction count and percentage for each criterion and identifies the most consulted criterion.

This keeps telemetry collection and analytics processing as separate responsibilities.


#### Catalina – Architectural Pattern Contribution

The application follows an MVVM-based separation between the UI, application state and data/services.

Catalina's implementation contributes to this architecture through the restaurant comparison and recommendation flow:

`HomeScreen → HomeViewModel → RestaurantRepository / TelemetryService`

`HomeViewModel` manages:

- The currently selected restaurant.
- Current/reported waiting-time context.
- Whether a high-wait context exists.
- Access to the alternative restaurant recommendation.
- BQ3 telemetry interactions.
- The authenticated user ID used by BQ3 telemetry.

The ViewModel delegates restaurant access and recommendations to `RestaurantRepository` and analytics event recording to `TelemetryService`.

BQ3 result processing is kept separately in `BQ3AnalyticsService`.

This avoids placing recommendation, state-management, Firestore telemetry and analytics-processing logic directly inside the UI.


#### Catalina – Design Pattern Contribution

Catalina implemented the **Strategy behavioral design pattern** for restaurant recommendations.

The common interface is:

`RestaurantRecommendationStrategy`

The available implementations are:

- `FasterRestaurantStrategy`
- `SmartRestaurantStrategy`

`RestaurantRepository` depends on the strategy interface instead of containing a fixed recommendation algorithm.

The default implementation is `SmartRestaurantStrategy`, which ranks alternatives using waiting time, distance, rating and average menu price.

This allows the recommendation algorithm to be changed without modifying the UI flow or the repository's public recommendation method.


#### Catalina – View Contribution

Catalina contributed to `WriteReviewScreen` by integrating the dish-photo flow into the existing review view.

The view supports camera/gallery selection, photo preview, removal or replacement of the selected image, cancellation and publishing a review without requiring a photo.

This contribution preserves the existing review functionality while adding the sensor interaction required for Sprint 2.


### 4.3 ⚠️

⚠️

# Kotlin app
## 1. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ4** - How often do students open dish photos when they inspect a restaurant menu?| Type 2 | Karin | Kotlin | Shows whether dish photos get attention. The result is the share of menu inspection events where a student opened a photo  |
| **BQ6** - How much time on average do students spend configuring price, distance, and dietary filters before selecting a restaurant? | Type 2 | Samuel | Kotlin | Analyzes decision friction in restaurant discovery based on campus building origin, budget, and dietary preferences. |

* BQ4 was changed to make it more specific and measurable. The new version focuses on how often students open dish photos during menu inspection, which can be directly measured through telemetry events. 

## 2. Analytics Pipeline
### BQ4
<img width="482" height="562" alt="aaaaaa drawio" src="https://github.com/user-attachments/assets/6d7f3cc2-dd74-4190-9cdc-378162f4ecab" />


When a student opens a dish photo, the app saves an event. The event goes through RestaurantViewModel and AnalyticsRepository, which adds a session ID. The app saves it in the background in Cloud Firestore (telemetry_events). A Python service reads the events from Firestore and keeps only the menu inspection events. Then it counts the events where a photo was opened and calculates the percentage: photo events divided by all menu inspection events. This percentage is the BQ4 result. The QR review events are also saved, but BQ4 does not use them.

### BQ4 events
| Event | When | Params |
|---|---|---|
| `karin_bq_menu_inspection` | The student opens a dish photo in a restaurant menu | "restaurant_id", "dish_id", "dish_count", "checked_photos", `session_id` |
| `qr_review_submission` | The student scans the QR and sends or cancels the review | "restaurant_id", "rating", "is_completed", "session_id" |

### BQ6
<p align="center">
  <img src="https://github.com/user-attachments/assets/e3ded957-41ac-4fee-bc1a-0a037a1ebf1d" alt="Analytics pipeline BQ6" width="550" />
</p>

When a student configures filters in ExploreScreen and clicks "Apply Filters", the app records the duration of the configuration session (in seconds) along with the selected origin building, budget range, and dietary restrictions (vegan, gluten-free). The event is dispatched via `AnalyticsRepository` with an active session ID and persisted to Cloud Firestore (`telemetry_events`). The Python analytics microservice (`analytics_pipeline/app.py`) queries Firestore, extracts all `samuel_bq_filter_session` events, computes the average duration in seconds, categorizes times into distribution buckets (`<5s`, `5-10s`, `10-20s`, `>20s`), and identifies the most consulted campus reference buildings (ML, RGD, Franco, SD, C, W).

### BQ6 events
| Event | When | Params |
|---|---|---|
| `samuel_bq_filter_session` | The student adjusts dining filters and clicks "Apply Filters" | "duration_sec", "building", "budget_range", "is_vegan", "is_gluten_free", `session_id` |

## 3. Architectural Design
### a. Architecture:
#### Overall System Structure

<img width="700" height="1000" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/5db1cb2a-0d77-44e6-be20-f7ec8ab2775c" />

Justification
The application is organized into User Interface (UI), ViewModel, and repository layers, primarily following the MVVM pattern. Jetpack Compose screens do not access Firestore directly; instead, they use ViewModels that delegate access to the repositories.
Firebase serves as the primary backend: authentication handles user management and password recovery, while Cloud Firestore stores data regarding restaurants, users, reviews, and telemetry events.
The Python pipeline is decoupled from the Android application; it consumes events from "telemetry_events" and calculates BQ4/BQ6 metrics. This separation ensures that analytical processing does not depend on mobile presentation logic.

### b. Architecture design:
#### Communication Between Main Components
<img width="1500" height="400" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/9145deb3-d275-4f3a-ad69-dffb671f9e25" />

Justification:
Communication in the app goes in one direction: the screen talks to the ViewModel, the ViewModel talks to the repository, and the repository talks to the external service (Firebase). This way the screens do not know anything about Firebase or how the data is saved. For example, ReviewScreen does not write to Firestore: it sends the action to ReviewViewModel, which uses RestaurantRepository and AnalyticsRepository. The state comes back the other way with StateFlow: the repository or ViewModel updates it and the Compose screen redraws by itself. Because of this, changes like a new restaurant rating or a login state show up in the UI without extra code.


### c. Design patterns and tactics:
#### Desing patterns
| Category | Pattern | Where | Responsible | Why |
|---|---|---|---|---|
| Architectural | MVVM | `ReviewScreen`, `ReviewViewModel`, `RestaurantRepository` | Karin | The screen and the logic are separate, so we can test the logic.|
| Data access | Repository | `PopularDishesRepository`, `RestaurantRepository.saveReview` | Karin |The ViewModel does not know about Firestore|
| Creational | Dependency Injection | `ReviewViewModel(analyticsRepository, restaurantRepository)` | Karin |We can use mocks in the unit tests.|
| Behavioral | Observer | `StateFlow` + `collectAsState` in `RestaurantDetailScreen` | Karin |The screen updates when the data changes.|
| Structural | Facade | `AnalyticsRepository.logEvent` | Karin |One call hides the local list, the Firestore write and the HTTP send.|
| Architectural | MVVM | `ExploreScreen`, `MapScreen`, `RestaurantViewModel` | Samuel | The UI passively observes reactive ViewModels via StateFlow, separating GIS rendering and filter logic from data streams. |
| Data access | Repository | `RestaurantRepository`, `AnalyticsRepository` | Samuel | Acts as Single Source of Truth, handling in-memory caching and real-time synchronization with Cloud Firestore. |
| Behavioral | Observer | `StateFlow` + `collectAsStateWithLifecycle` in `ExploreScreen` & `MapScreen` | Samuel | The screen updates reactively when filters, distance thresholds, or reference buildings change without tight coupling. |
| Behavioral | Strategy | Dynamic filtering predicates & campus walking distance calculation in `RestaurantRepository` | Samuel | Interchangeable filtering strategies based on user criteria (origin building, max walking time, budget, dietary restrictions). |
| Structural | Adapter | `AndroidBridge` interface in `MapScreen` | Samuel | Bridges external Leaflet JavaScript map click events with native Jetpack Compose callback methods. |


#### Architectural Tactics
| Quality attribute | Tactic | Where | Responsible |
|---|---|---|---|
| Security | Authentication | Password recovery through Firebase Auth reset email | Karin |
| Security | Input validation | "validateEmail" is applied before "resetPassword" calls Firebase | Karin |
| Security | Limit exposure of information | Generic reset message, so account existence is not revealed | Karin |
| Security | Least privilege | Camera permission is requested at runtime only when the QR scanner opens | Karin |
| Performance | Asynchronous processing | AnalyticsRepository.logEvent sends events to Firestore in the background, so the screen never waits for the network | Karin |
| Performance | Caching | The BQ4 analytics reader caches the Firestore pages for 10 seconds | Karin |
| Maintainability | Separation of concerns | Telemetry collection ("AnalyticsRepository") is separated from BQ4 processing ("bq4_analysis.py") | Karin |
| Testability | Dependency injection | ViewModels receive repositories through the constructor, so JUnit tests use Mockito mocks | Karin |
| Performance | Caching | `RestaurantRepository` maintains an in-memory cache of restaurants and menu items to prevent redundant Firestore network reads | Samuel |
| Performance | Pre-computation | Pre-computed walking distance matrix per campus building (ML, C, RGD, Franco, SD, W) for instant client-side calculation | Samuel |
| Security | Data Minimization | Campus location is determined through user-selected origin building without harvesting background GPS traces | Samuel |
| Maintainability | Layered Separation | Cartographic Leaflet web engine is decoupled from native Compose navigation via strongly typed bridge interfaces | Samuel |


## 4. Implemented Features
We chose a over c

### 4.1 Karin
| Item | Feature |
|---|---|
| a. Sensor |QR scanner with the real camera and a runtime camera permission request  |
| b. Type 2 BQ | Telemetry for dish photo inspection and QR visits, and the analytics that calculates the percentage |
| d. Smart | "Popular with students" label: it recommends the most viewed dishes of a restaurant, using the real behavior of other users (telemetry events). |
| e. Authentication | Password recovery by Firebase reset email, from the login screen |
| f. External service | QR reviews saved in the backend (Cloud Firestore): rating, comment and user id go to the reviews collection, and the restaurant rating and review count are updated.  |

### 4.2 Samuel
| Item | Feature |
|---|---|
| c. Context-Aware | Campus-aware dining discovery: The app dynamically recalculates walking times, contextual distance badges ("X min walk from [Building]"), and reachable eateries based on the student's selected campus reference building (ML, C, RGD, Franco, SD, W). |
| b. Type 2 BQ | BQ6: Filter session duration tracking (`samuel_bq_filter_session`) measuring time spent configuring price, distance, and dietary criteria, processed by the Python Flask microservice to compute averages and distribution histograms. |
| d. Smart | Interactive Campus Map with spatial building routing and multi-criteria constraint solver: cross-references geographic coordinates of campus buildings and restaurants with budget, dietary, and walking-time constraints. |
| e. Authentication | Firebase Authentication: user registration, login, institutional email domain validation (`@uniandes.edu.co`), session persistence, and secure logout in ProfileScreen. |
| f. External service | Google Cloud Firestore & GIS Web Tile Services: bidirectional synchronization of restaurant catalog and telemetry events to Cloud Firestore, along with real-time satellite tile streaming from Esri and OpenStreetMap. |

## 5. Ethics Video

⚠️