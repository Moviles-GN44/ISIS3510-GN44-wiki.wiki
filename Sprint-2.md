# Sprint 2 – App Implementation

## 1. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ5** – What is the completion rate of users scanning a QR code at a physical location to leave a review versus users searching manually to leave a review? | Type 2 | Felipe Boada | Flutter | Shows whether scanning the QR helps or hurts users finishing a review, since QR reviews are the most reliable data. |
| **BQ3** – Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences? | Type 2 | Catalina Álvarez | Flutter | Helps identify which information students consult the most when comparing dining options, so the app can understand which criteria are more relevant during the decision process. |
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

`User interaction → View → HomeViewModel / interaction handler → TelemetryService → Cloud Firestore (telemetry_events)`

| Event | When | Params |
|---|---|---|
| restaurant_comparison_criterion | User checks the distance/location of a restaurant | criterion: distance, restaurantId |
| restaurant_comparison_criterion | User opens or consults the restaurant menu | criterion: menu, restaurantId |
| restaurant_comparison_criterion | User interacts with the alternative shown because of a high waiting-time context | criterion: waiting_time, restaurantId |
| restaurant_comparison_criterion | User consults restaurant menu information where prices are displayed | criterion: price, restaurantId |
| restaurant_comparison_criterion | User consults restaurant menu information where dietary tags are displayed | criterion: dietary_preferences, restaurantId |

The events are stored in the `telemetry_events` collection. They can later be grouped by `criterion` to compare how often each type of information is consulted during the restaurant decision process.

When an authenticated user is available, the user's UID can also be included in the telemetry event.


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
| b. Type 2 BQ | BQ3 comparison analytics to track which information students consult when comparing dining options |
| c. Context aware | Detects a high waiting-time context using current/reported waiting information and offers the user a restaurant alternative |
| d. Smart | Ranks restaurant alternatives using waiting time, walking distance, rating and average menu price |
| e. Authentication | Associates BQ3 comparison telemetry with the currently authenticated user's UID |
| f. External service | Sends BQ3 comparison telemetry to the `telemetry_events` collection in Cloud Firestore |


#### Catalina – BQ3

**BQ3:** Which information do students use the most when comparing dining options: price, distance, estimated waiting time, menu availability, or dietary preferences?

The implementation records restaurant comparison interactions using the existing `restaurant_comparison_criterion` telemetry event.

The five comparison criteria covered are:

- Price
- Distance
- Estimated waiting time
- Menu availability
- Dietary preferences

The events are sent through `TelemetryService` and stored in the `telemetry_events` collection in Firestore.

These events can later be grouped by criterion to compare how often each type of information is consulted during the restaurant decision process.

When an authenticated user is available, the user's UID can also be associated with the telemetry event.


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

The general telemetry flow is:

`User interaction → View / HomeViewModel → TelemetryService → Cloud Firestore`

⚠️ Firestore persistence could not yet be verified from the Flutter Web environment because the shared Firebase project does not currently include the Firebase Web configuration in the repository.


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

The ViewModel delegates restaurant access and recommendations to `RestaurantRepository` and analytics operations to `TelemetryService`.

This avoids placing recommendation, state-management and Firestore telemetry logic directly inside the UI.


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


## 5. Ethics Video

⚠️