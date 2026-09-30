# Sprint 2 – Implementation, Hardware Integration, and Analytics Pipeline

> **Course:** ISIS-3510 Mobile Application Development  
> **Institution:** Universidad de los Andes  
> **Team:** Group GN-44 (*Uniandes Food*)  
> **Repository:** [Kotlin App Repository](https://github.com/Moviles-GN44/Kotlin-app)  
> **Wiki Documentation:** [Sprint 2 Wiki Documentation](https://github.com/Moviles-GN44/Kotlin-app/wiki/Sprint-2)

---

## 1. System Architecture & Engineering Design

*Uniandes Food* adheres to the **Model-View-ViewModel (MVVM)** architectural pattern combined with **Unidirectional Data Flow (UDF)**, state containment with Kotlin `StateFlow`, and reactive real-time synchronization with **Google Cloud Firestore**.

### 1.1 Architectural Layers & Data Flow

```mermaid
graph TD
    subgraph UI_Layer ["UI / Presentation Layer (Jetpack Compose)"]
        FS[FiltersScreen]
        ES[ExploreScreen]
        RDS[RestaurantDetailScreen]
        SQS[ScanQrScreen - CameraX / ML Kit]
        RS[ReviewScreen]
    end

    subgraph ViewModel_Layer ["State & ViewModel Layer"]
        FVM[FiltersViewModel]
        RVM[RestaurantViewModel]
        RevVM[ReviewViewModel]
        AVM[AuthViewModel]
    end

    subgraph Repository_Layer ["Repository & Domain Logic"]
        RR[RestaurantRepository]
        AR[AnalyticsRepository]
        AuthR[AuthRepository]
    end

    subgraph Remote_Layer ["Cloud & Analytics Pipeline"]
        FS_DB[(Cloud Firestore: 'restaurants')]
        FS_TEL[(Cloud Firestore: 'telemetry_events')]
        FLASK[Flask Analytics Pipeline Dashboard - localhost:5000]
        MATPLOT[Matplotlib Automated Chart Exporter]
    end

    FS -->|User Inputs & Building Pick| FVM
    ES -->|Category / Dietary Filters| RVM
    RDS -->|Select Dining Spot| RVM
    SQS -->|Scans QR Code| RevVM
    RS -->|Submit 1-5 Star Review| RevVM

    FVM -->|Log Filter Session BQ6| AR
    RVM -->|Listen to Real-Time Updates| RR
    RDS -->|Log Menu Inspection BQ4| AR
    RevVM -->|Submit Review & Update Rating| RR
    RevVM -->|Log Review Submission| AR

    RR <-->|Real-time Snapshot Listener & Batch Writes| FS_DB
    AR -->|Async Telemetry Ingestion| FS_TEL

    FS_TEL -->|REST Polling & Live Feed| FLASK
    FS_TEL -->|High-Res PNG Generation| MATPLOT
```

---

## 2. Component Catalog & Feature Implementations

### 2.1 Context-Aware Building Proximity & Multi-Building Filtering
The application allows students to calculate exact walking distances dynamically from any of the **6 major campus buildings**:
- `ML` (Mario Laserna)
- `RGD` (Roberto Franco / RGD)
- `Franco` (Edificio Franco)
- `SD` (Santodomingo)
- `C` (Edificio C)
- `W` (Edificio W)

All walking distances are computed in-memory with zero heap churn, sorting results by proximity while respecting budget and dietary restrictions.

### 2.2 Dietary Restraints & Health Transparency
Filters strictly isolate authentic campus food availability:
- **Vegan / Vegetarian**: Dishes with 100% plant-based ingredients.
- **Gluten-Free / Celiac Safe**: Certified recipes avoiding wheat, rye, or cross-contamination.

### 2.3 Traffic-Light Queue & Wait-Time Badging
- 🟢 **Fast (`< 5 MIN WAIT`)**: Low queues, immediate meal pickups.
- 🟡 **Moderate (`5-10 MIN WAIT`)**: Standard turnaround time.
- 🔴 **Long (`> 10 MIN WAIT`)**: Peak-hour rush.

### 2.4 CameraX & ML Kit Hardware Sensor QR Scanner
- Integrated with `androidx.camera.view.PreviewView` and Google ML Kit Barcode Scanning.
- Includes a dedicated physical **Flashlight / Torch toggle button** (`cameraControl.enableTorch(isTorchOn)`), ensuring smooth scanning in dim basement food courts.
- Restricts navigation strictly to valid registered campus restaurant QR codes.

### 2.5 Dynamic Rating Engine (Incremental Weighted Average)
Restaurants with zero initial reviews display **`N/A ★ (No reviews yet)`**.  
When a student scans a restaurant's in-store QR code and submits a rating $R_{\text{new}}$:
$$\bar{R}_{\text{updated}} = \frac{(\bar{R}_{\text{old}} \times N_{\text{old}}) + R_{\text{new}}}{N_{\text{old}} + 1}$$
The new average and review count $N + 1$ are instantaneously committed to Cloud Firestore and propagated across all active client devices.

---

## 3. Cloud Firestore Data Schema

### 3.1 `restaurants` Collection
Stores 100% real campus dining spots:
- `id`: Document ID (e.g., `el_toro_rgd`, `one_burrito_ml`).
- `name`: Commercial name.
- `category`: Category string (`Executive Lunch`, `Fast Food`, etc.).
- `buildingTag`: Campus building location.
- `walkDistancesFromBuilding`: Map of minutes from each building (e.g., `{"ML": 4, "RGD": 1, "SD": 5}`).
- `waitTimeCategory`: `FAST`, `MODERATE`, or `LONG`.
- `waitTimeLabel`: Display string (`"< 5 MIN WAIT"`).
- `rating`: Double precision float (initialized at `0.0`).
- `reviewCount`: Integer (initialized at `0`).
- `averagePriceCOP`: Price integer in Colombian Pesos.
- `paymentMethods`: Array of strings (`["Nequi", "Cards", "Cash"]`).
- `isVeganFriendly`: Boolean.
- `isGlutenFreeFriendly`: Boolean.
- `menu`: Array of dish objects with `id`, `name`, `description`, `priceCOP`, `formattedPrice`, `isVegan`, `isGlutenFree`.

---

## 4. Analytics Pipeline & Business Questions

```mermaid
sequenceDiagram
    autonumber
    participant App as Android / Flutter Client
    participant Firestore as Cloud Firestore (telemetry_events)
    participant Flask as Flask Server (localhost:5000)
    participant Dashboard as Web Dashboard UI (Chart.js)

    App->>Firestore: logEvent("samuel_bq_filter_session", params)
    App->>Firestore: logEvent("karin_bq_menu_inspection", params)
    App->>Firestore: logEvent("qr_review_submission", params)
    Dashboard->>Flask: GET /api/stats (Every 2 seconds)
    Flask->>Firestore: Fetch telemetry documents via REST API
    Firestore-->>Flask: JSON document payload
    Flask-->>Dashboard: Aggregated JSON Metrics (BQ6, BQ4, QR stats)
    Dashboard->>Dashboard: Re-render Chart.js graphs & KPI summaries
```

### 4.1 Samuel's Business Question (BQ6 - Type 2)
> *"¿Cuánto tiempo en promedio gasta un estudiante configurando filtros de precio, distancia y dietas antes de elegir restaurante?"*
- **Event Name:** `samuel_bq_filter_session`
- **Logged Parameters:** `selectedBuilding`, `duration_sec`, `filters_count`, `max_walk_time_min`, `budget_range`, `is_vegan`, `is_gluten_free`.
- **Analytical Output:** Real-time duration histogram (`< 5s`, `5-10s`, `10-20s`, `> 20s`), building preference distribution, and dietary frequency chart.

### 4.2 Karin's Business Question (BQ4 - Type 2)
> *"¿Qué porcentaje de estudiantes revisa fotos del menú antes de decidir?"*
- **Event Name:** `karin_bq_menu_inspection`
- **Logged Parameters:** `restaurant_id`, `dish_count`, `checked_photos`.
- **Analytical Output:** Ratio of photo-driven inspections vs. direct navigation, and ranking of most-inspected dining venues.

---

## 5. Cross-Platform Integration Guide for Flutter Subteam

To guarantee consistent telemetry and real-time synchronization across both Android and Flutter codebases, the Flutter subteam can connect directly to Firestore using the following standardized implementation:

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:uuid/uuid.dart';

class TelemetryService {
  static final FirebaseFirestore _firestore = FirebaseFirestore.instance;
  static const _uuid = Uuid();

  /// Log telemetry event to the shared Firestore pipeline
  static Future<void> logEvent({
    required String eventName,
    required Map<String, dynamic> params,
  }) async {
    final eventId = _uuid.v4();
    final timestamp = DateTime.now().millisecondsSinceEpoch;

    await _firestore.collection('telemetry_events').doc(eventId).set({
      'eventId': eventId,
      'eventName': eventName,
      'timestamp': timestamp,
      'platform': 'Flutter',
      'params': params,
    });
  }

  /// Samuel's BQ6 - Filter Session Duration
  static Future<void> logFilterSession({
    required String selectedBuilding,
    required int durationSeconds,
    required int filtersCount,
    required double maxWalkTimeMinutes,
    required String budgetRange,
    required bool isVegan,
    required bool isGlutenFree,
  }) async {
    await logEvent(
      eventName: 'samuel_bq_filter_session',
      params: {
        'bq_author': 'Samuel',
        'building': selectedBuilding,
        'duration_sec': durationSeconds,
        'filters_count': filtersCount,
        'max_walk_time_min': maxWalkTimeMinutes,
        'budget_range': budgetRange,
        'is_vegan': isVegan,
        'is_gluten_free': isGlutenFree,
      },
    );
  }
}
```

---

## 6. Sprint 2 Ethics & Privacy Video Script (6-Minute Breakdown)

- **Video Title:** *Uniandes Food: Ethical Engineering, Privacy Safeguards & Campus Inclusivity*
- **Target Duration:** 6 minutes (360 seconds)
- **Speakers:** Group GN-44 Members

### Minute-by-Minute Breakdown

| Timestamp | Topic & Focus | On-Screen Visuals | Key Talking Points |
| :--- | :--- | :--- | :--- |
| **0:00 - 1:00** | **Introduction & Problem Context** | App Home Screen, campus footage | Welcome to *Uniandes Food*. Explaining the ethical responsibility of campus food platforms: student budgets are constrained, break times are short, and dietary needs are critical. |
| **1:00 - 2:15** | **Privacy by Design & Telemetry Ethics** | Analytics Pipeline Dashboard, Firestore live stream | Demonstrating our telemetry pipeline. Emphasizing **zero PII (Personally Identifiable Information)** collection: we track anonymous session metrics (filter duration, building tags) without tracking student identities, student IDs, or location coordinates outside campus. |
| **2:15 - 3:30** | **Allergen Transparency & Food Safety** | Dietary Filters (Vegan & Gluten-Free), Detailed Dish Cards | Ethical commitment to health: gluten allergies and celiac safety. Why verified allergen tagging is treated with zero-tolerance for false classifications. Removing ambiguous labels to prevent health hazards. |
| **3:30 - 4:45** | **Queue Fairness & Wait-Time Accuracy** | Traffic-light badges (`< 5 min`, `5-10 min`, `> 10 min`) | Promoting fair restaurant competition: avoiding algorithmic bias towards big franchises. Highlighting real walking distances and honest queue estimations so students can make informed, stress-free decisions. |
| **4:45 - 5:30** | **Camera Hardware & In-Store Review Integrity** | CameraX QR Scanner, Torch toggle, Star Review submission | QR scanning requires in-store physical presence to leave a review. This prevents review bombing, fake ratings, and ensures community trust in food quality. |
| **5:30 - 6:00** | **Conclusion & Future Outlook** | Team summary slide, GitHub repository link | Summarizing the Sprint 2 deliverables: robust Kotlin implementation, live analytics pipeline, and ethical engineering principles. |
