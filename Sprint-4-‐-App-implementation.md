# 1️⃣ Value proposition
Value proposition justification



- Revenue model
- Implemented features summary
- Collected data justification

---

# 2️⃣ Micro-optimization strategies
## Feature analyzed
## Initial profiler results
## Optimization implemented
## Code snippets
## Final profiler results
## Before vs after comparison

---

# 3️⃣ Sprint functionalities and Business Questions (BQs)
*(Nota: Es obligatorio diferenciar qué funcionalidades y BQs corresponden a cada sprint)*

## Sprint 2 
### Funcionalidades
| Functionality | Description |
|---|---|
| **Authentication** | Users can securely register and log into the application using Supabase authentication services. The feature manages user sessions and credentials validation to control access to the platform. |
| **Sensor Functionality — GPS Coordinates** | The application uses device GPS sensors to retrieve real-time user coordinates. This functionality supports ride tracking, map visualization, and live rider/driver positioning. |
| **Type 2 Question Functionalities** | The app implements analytical features related to Business Questions, including rider cancellation probability, driver/rider ratings, and dynamic information cards displayed on the home page. |
| **External Services Integration** | The application integrates external services such as Supabase for backend/database management and Mapbox for map rendering, geolocation, and route visualization. |
| **Context-Aware Features** | The app adapts functionality depending on contextual information such as nearby riders, active rides, or battery conditions. Examples include ride proximity behaviors and adaptive UI behavior for specific scenarios. |
| **Smart Notifications** | The application sends intelligent notifications when users are geographically close to each other or when important ride-related events occur. |


### Business Questions (BQs)
*Note: some questions were implemented by different members for both platforms*

| BQ | Type | Description |
|---|---|---|
| **BQ 1 — What is the rating of a driver?** | **Type 2 — Analytical question** | This Business Question allows users to evaluate driver reputation and reliability using historical ratings and ride feedback data. The application processes rating information collected after rides and calculates average scores per driver through rating statistics and ranking visualizations. |
| **BQ 2 — How far is my driver/rider from me right now?** | **Type 2 — Analytical question** | This Business Question calculates the approximate real-time distance between users participating in the same ride. The application uses live shared locations and map services to visualize nearby riders and drivers using markers and distance indicators directly on the map interface. |
| **BQ 3 — What are the cancellation odds of a rider/driver?** | **Type 2 — Analytical question** | This Business Question estimates the probability that a rider or driver may cancel a ride based on historical ride behavior and cancellation patterns. The collected ride history data is analyzed to generate cancellation percentages and behavioral trends for users. |
| **BQ 4 — What are the most repeated routes during each hour of the day?** | **Type 4 — Descriptive analytics question** | This Business Question identifies mobility demand patterns by analyzing which routes are repeated most frequently during specific hours of the day. The dashboard visualizes the most common routes grouped by hour using aggregated ride information. |
| **BQ 5 — Which drivers have the highest ride completion rate and total number of offers?** | **Type 3 — Features analysis question** | This Business Question analyzes driver performance and platform engagement by comparing ride completion rates and total ride offers. The results can support decisions related to driver visibility, recommendation systems, reliability badges, and identifying drivers who may require additional support to complete more rides successfully. |

## Sprint 3 

| Functionality | Description |
|---|---|
| **Ride Scheduling** | Users can create and schedule rides by selecting routes, departure times, and destinations inside the application. |
| **Driver Cancellation Probability** | The application analyzes historical ride information to estimate the probability that a driver may cancel a ride. |
| **Rider Rating System** | Users can evaluate riders using ride feedback and rating statistics to improve trust and reliability inside the platform. |
| **User Registration Feature** | New users can create accounts by providing personal information, credentials, and role-related data. The registration flow validates user information and stores account data securely using Supabase services. |
| **Live Rider/Driver Distance Tracking** | The application calculates and visualizes approximate real-time distances between riders and drivers participating in the same ride. |
| **Dashboard and Analytics Features** | The system includes analytical visualizations and Business Question dashboards generated from collected ride and user data. |


### Business Questions (BQs)

| BQ | Type | Description |
|---|---|---|
| **BQ 1 — When are users scheduling their rides?** | **Type 4 — Descriptive analytics question** | This Business Question analyzes at what times users usually schedule rides. The collected scheduling timestamps help identify peak planning hours and mobility behavior patterns across the platform. |
| **BQ 2 — What is the percentage of cancellation for a driver?** | **Type 2 — Analytical question** | This Business Question evaluates driver cancellation behavior by calculating cancellation percentages using historical ride information. The results help identify reliability patterns and improve trust within the platform. |
| **BQ 3 — What is the rating of a rider?** | **Type 2 — Analytical question** | This Business Question allows users to evaluate rider reputation and reliability using historical ratings and ride feedback data. The application processes rating information collected after rides and calculates average scores per rider through rating statistics and ranking visualizations. |
| **BQ 4 — Which riders have not completed a trip recently, and how many days have passed since their last trip?** | **Type 2 — Direct user experience improvement** | This Business Question identifies riders who have not recently completed trips and calculates the number of days since their latest activity. The results can support personalized notifications, ride recommendations, and engagement strategies to improve user retention and platform activity. |


## Sprint 4 
| Functionality | Description |
|---|---|
| **Reservation Management** | Users can reserve available rides and manage participation within scheduled trips. |
| **Vehicle Management** | Drivers can register and manage vehicle-related information associated with their accounts and rides. |
| **Zone Management** | The application manages geographical zones used for ride organization and destination handling. |
| **Registration Draft Persistence** | The application locally saves unfinished registration forms to prevent user data loss during interruptions or connectivity problems. |
| **Theme Customization Settings** | Users can switch between light mode and dark mode through the settings interface, allowing a more personalized and accessible user experience. |
| **Payments Management** | The application is integrating payment-related functionalities to support ride payments, transaction management, and future monetization features within the platform. |
### Business Questions (BQs)

---

# 4️⃣ Design Details and Strategies

## Registration Draft Persistence

### Eventual connectivity strategy
The application implements network-aware behaviors during the registration process to avoid failed requests and improve user experience under unstable connectivity conditions. `NetworkHelper` is integrated into the registration flow to detect network availability before attempting remote registration operations.

Additionally, partially completed registration information is preserved locally, allowing users to continue the process after interruptions or temporary connectivity failures.

Relevant components:
- `NetworkHelper`
- `RegisterViewModel`
- `AuthRepository`

### Local storage strategy
HappyRide implements local draft persistence for registration forms using `RegisterDraftManager`. This feature stores partially completed registration information locally to prevent data loss when users close the application or experience interruptions during the registration process.

This strategy improves usability and reduces frustration caused by re-entering information repeatedly.

Relevant components:
- `RegisterDraftManager`
- `RegisterViewModel`
- `SharedPreferences`

### Multi-threading strategy
The registration flow uses asynchronous operations through Kotlin coroutines to prevent blocking the main UI thread during authentication and remote account creation processes.

Repositories and services execute network operations in the background while Compose UI components remain responsive during loading and validation operations.

Relevant components:
- Coroutines
- `AuthRepository`
- `AuthService`
- `RegisterViewModel`

## Reservation Management

### Eventual connectivity strategy
The reservation flow uses connectivity-aware behaviors to reduce failures during ride reservation requests. The application can detect unstable network conditions and provide safer user feedback before attempting reservation-related operations.

Repositories are designed to centralize connectivity checks and remote interactions.

Relevant components:
- `NetworkHelper`
- `TripRepository`
- `Reservation-related services`

### Multi-threading strategy
Reservation-related operations are executed asynchronously using Kotlin coroutines to avoid UI freezing during ride loading, reservation creation, and remote synchronization operations.

Relevant components:
- Coroutines
- `TripRepository`
- `TripService`
- ViewModels using `viewModelScope`

## Theme Customization Settings

### Local storage strategy
The application stores theme preferences locally using `SessionManager`, allowing users to preserve dark mode or light mode preferences between sessions and application restarts.

This feature improves personalization and accessibility within the application.

Relevant components:
- `SessionManager`
- Theme state management
- `SharedPreferences`

### Multi-threading strategy
Theme updates are managed reactively through Compose state management, allowing UI updates to occur efficiently without blocking user interaction.

Relevant components:
- Compose state
- `mutableStateOf`
- `remember`

## Payments Management

### Eventual connectivity strategy
The payments module is being designed with connectivity-aware behaviors to safely handle transaction-related operations under unstable network conditions. Future implementations include validation and synchronization mechanisms to reduce inconsistent payment states.

### Multi-threading strategy
Payment-related operations are intended to execute asynchronously using Kotlin coroutines and repository-based background processing to ensure responsive UI interactions during transaction processing.

Relevant components:
- Coroutines
- Repository layer
- Payment services

## Global Session and Cache Management

### Eventual connectivity strategy
HappyRide implements a global session expiration mechanism to gracefully handle invalid or expired authentication sessions. The application observes asynchronous session events and safely redirects users to the authentication flow when required.

This prevents users from interacting with unauthorized or inconsistent data during connectivity failures or expired sessions.

Relevant components:
- `SessionEvents`
- `SessionManager`
- `MainActivity`
- Navigation Compose

### Local storage strategy
User session tokens and identifiers are stored locally using `SessionManager`, allowing persistent authenticated sessions across application restarts.

Relevant components:
- `SessionManager`
- `SharedPreferences`

### Caching strategy
The application implements in-memory caching through `TripMemoryCache` to temporarily preserve trip-related information and improve responsiveness during navigation and intermittent connectivity scenarios.

Relevant components:
- `TripMemoryCache`
- Local temporary state preservation

### Multi-threading strategy
Session event handling is implemented using Kotlin Flows, coroutines, and `LaunchedEffect` to process asynchronous events safely without blocking the UI thread.

Relevant components:
- `LaunchedEffect`
- Kotlin Flow
- Coroutines
- `SessionEvents`