# Sprint 2 – App Implementation

## 1. Business Questions

| BQ | Type | Implemented by | Platform | Rationale |
|---|---|---|---|---|
| **BQ5** – What is the completion rate of users scanning a QR code at a physical location to leave a review versus users searching manually to leave a review? | Type 2 | Felipe Boada | Flutter | Shows whether scanning the QR helps or hurts users finishing a review, since QR reviews are the most reliable data. |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |


## 2. Analytics Pipeline

⚠️

**BQ5 events**:
| Event | When | Params |
|---|---|---|
| review_flow_started | Scanner opens | – |
| review_method_selected | Valid QR scanned or restaurant picked manually | method: qr or manual |
| review_published | Review saved | method, verified |


## 3. Architectural Design

### 3.1 Architecture
⚠️

### 3.2 Architecture Design
⚠️

### 3.3 Design Patterns

| Category | Pattern | Where | Responsible | Why |
|---|---|---|---|---|
| Creational | **Singleton** | AuthRepository.instance | Felipe | The app has exactly one user session and one instance with a global access point. |
| Structural | Adapter | AuthRepository and ReviewRepository | Felipe | Firebase returns its own types and the repositories convert them into the app's types, so ViewModels can work with the data. |
| Behavioral | Observer | ChangeNotifier + ListenableBuilder and authStateChanges() stream | Felipe | Views subscribe to ViewModels and redraw when notified and AuthViewModel observes the session to react to sign-in and sign-out. |
| ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |

### 3.4 Architectural Tactics

| Quality attribute | Tactic | Where | Responsible |
|---|---|---|---|
| Availability | Failover to local storage | Reviews published without connection are stored by Firestore on the device and synced when the connection returns | Felipe |
| Performance | Caching | The local cache answers review reads when offline | Felipe |
| Performance | Asynchronous processing | Firebase calls and telemetry run asynchronously| Felipe |
| Security | Authentication | Only @uniandes.edu.co accounts can publish reviews | Felipe |
| Security | Input validation | QR payload must be an existing restaurant | Felipe |
| Maintainability | Modularization | Features split into View / ViewModel / Repository layers | Felipe |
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

### 4.2 ⚠️

### 4.3 ⚠️


## 5. Ethics Video

⚠️
