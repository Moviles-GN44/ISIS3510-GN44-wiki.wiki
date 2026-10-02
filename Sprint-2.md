# Sprint 2 – App Implementation

## 1. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ5** – What is the completion rate of users scanning a QR code at a physical location to leave a review versus users searching manually to leave a review? | Type 2 | Felipe Boada | Flutter | Shows whether scanning the QR helps or hurts users finishing a review, since QR reviews are the most reliable data. |
| **BQ3** – Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences? | Type 2 | Catalina Álvarez | Flutter | Helps identify which information students use the most when comparing dining options, so the app can understand which criteria are more relevant during the decision process. |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |


## 2. Analytics Pipeline

⚠️ **Analytics pipeline diagram pending**

### BQ5 events

| Event | When | Params |
|---|---|---|
| review_flow_started | Scanner opens | – |
| review_method_selected | Valid QR scanned or restaurant picked manually | method: qr or manual |
| review_published | Review saved | method, verified |

### BQ3 events

BQ3 tracks interactions with information used by students while comparing restaurants. These interactions are sent from the Flutter app to the telemetry service and stored in Cloud Firestore.

**Flow:**

`User interaction → Home View → HomeViewModel → TelemetryService → Cloud Firestore (telemetry_events)`

| Event | When | Params |
|---|---|---|
| restaurant_comparison_criterion | User interacts with comparison information | criterion, restaurantId |
| restaurant_comparison_criterion | User checks the distance/location of a restaurant | criterion: distance, restaurantId |
| restaurant_comparison_criterion | User opens the restaurant menu | criterion: menu, restaurantId |
| restaurant_comparison_criterion | User interacts with the faster alternative shown because of waiting time | criterion: waiting_time, restaurantId |

The events are stored in the `telemetry_events` collection. These interactions can later be aggregated by `criterion` to determine which information students use the most when comparing dining options.

⚠️ Price and dietary preferences are part of BQ3, but their interaction tracking is still pending.


## 3. Architectural Design

### 3.1 Architecture

⚠️ **Group architecture diagram and rationale pending.**


### 3.2 Architecture Design

⚠️ **Group architecture design diagram and rationale pending.**


### 3.3 Design Patterns

| Category | Pattern | Where | Responsible | Why |
|---|---|---|---|---|
| Creational | **Singleton** | AuthRepository.instance | Felipe | The app has exactly one user session and one instance with a global access point. |
| Structural | Adapter | AuthRepository and ReviewRepository | Felipe | Firebase returns its own types and the repositories convert them into the app's types, so ViewModels can work with the data. |
| Behavioral | Observer | ChangeNotifier + ListenableBuilder and authStateChanges() stream | Felipe | Views subscribe to ViewModels and redraw when notified and AuthViewModel observes the session to react to sign-in and sign-out. |
| Behavioral | **Strategy** | RestaurantRecommendationStrategy + FasterRestaurantStrategy | Catalina | The restaurant recommendation algorithm is separated from the repository and can be changed without modifying the UI or the repository logic. || ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |


### 3.4 Architectural Tactics

| Quality attribute | Tactic | Where | Responsible |
|---|---|---|---|
| Availability | Failover to local storage | Reviews published without connection are stored by Firestore on the device and synced when the connection returns | Felipe |
| Performance | Caching | The local cache answers review reads when offline | Felipe |
| Performance | Asynchronous processing | Firebase calls and telemetry run asynchronously | Felipe |
| Security | Authentication | Only @uniandes.edu.co accounts can publish reviews | Felipe |
| Security | Input validation | QR payload must be an existing restaurant | Felipe |
| Maintainability | Modularization | Features split into View / ViewModel / Repository layers | Felipe |
| Maintainability | Separation of concerns | BQ3 interaction handling is separated between the Home view, HomeViewModel and TelemetryService instead of placing analytics logic directly in the UI | Catalina |
| Performance | Asynchronous processing | BQ3 telemetry events are sent asynchronously to Firestore without placing the database operation directly in the UI | Catalina |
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
| b. Type 2 BQ | BQ3 comparison analytics to track which information students use when comparing dining options |
| c. Context aware | Detects a high waiting-time context using current/reported waiting information and offers the user a faster restaurant alternative |
| d. Smart | Ranks restaurant alternatives using waiting time, walking distance, rating and average menu price |
| e. Authentication | Associates BQ3 comparison telemetry with the currently authenticated user's UID |
| f. External service | Sends BQ3 comparison telemetry to the `telemetry_events` collection in Cloud Firestore |


#### Catalina – BQ3

**BQ3:** Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences?

The implementation records restaurant comparison interactions through `HomeViewModel` and `TelemetryService`. The events are stored in Firestore so they can later be grouped by comparison criterion to answer BQ3.

⚠️ Tracking for price and dietary-preference interactions is still pending.


#### Catalina – Sensor

The review flow includes access to the device camera so the user can take a photo of a dish when creating a restaurant review. The selected photo can be previewed and removed before publishing the review.


#### Catalina – Context-Aware Feature

When the current restaurant has a high waiting-time context, the app can offer a faster alternative. Recent student-reported waiting information is used when available, with the restaurant's default waiting information as a fallback.


#### Catalina – Smart Feature

The alternative restaurant is selected using multiple criteria instead of only one. The recommendation considers:

- Waiting time: 40%
- Walking distance: 25%
- Rating: 20%
- Average menu price: 15%

The currently selected restaurant and closed restaurants are excluded from the alternatives.


#### Catalina – Authentication

BQ3 telemetry can be associated with the currently authenticated user. The existing authentication flow provides the user's UID to the HomeViewModel, which passes it to the telemetry service when an interaction is recorded.

No new authentication flow was created; the implementation uses the existing authentication system.


#### Catalina – External Service

BQ3 uses Cloud Firestore as an external backend service. Comparison interactions are sent through `TelemetryService` and stored as documents in the `telemetry_events` collection.

Each comparison event contains information such as:

- Event name
- Timestamp
- Platform
- Comparison criterion
- Restaurant ID
- Authenticated user ID when available

⚠️ Firestore persistence could not yet be verified from the Flutter Web environment because the shared Firebase project does not currently include the Firebase Web configuration in the repository.


### 4.3 ⚠️

⚠️


## 5. Ethics Video

⚠️