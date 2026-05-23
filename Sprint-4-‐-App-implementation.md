# 1️⃣ Value proposition

HappyRide’s value proposition is to provide a reliable, structured, and data-driven carpooling experience that makes ride coordination easier for both riders and drivers. The app transforms informal ride coordination into a more organized process where users can create ride offers, reserve seats, evaluate reliability, manage cancellations, and complete the ride payment process inside the platform.

The main problem HappyRide solves is the uncertainty that usually appears in shared mobility experiences: riders do not always know which driver is more reliable, drivers do not always know which passengers to accept, and both sides may face confusion around schedules, cancellations, payments, and pickup coordination. HappyRide reduces this uncertainty by combining functional ride management features with data-based decision support.

### 🧩 Implemented Features Supporting the Value Proposition

The implemented features support the value proposition because they cover the main stages of the carpooling journey. Users can create an account, select their role, log in, create ride offers, reserve seats, and manage ride participation. Drivers can create trips by entering key information such as origin, destination, price, departure time, and vehicle. Riders can then view available offers and reserve a seat based on their needs.

The app also improves trust between users through rating features. Riders can rate drivers after a completed trip, and drivers can rate the riders who participated in the ride. This creates a reputation system that helps future users make better decisions. In addition, the app allows drivers to select which passengers will be part of a trip before it starts, giving them more control over the final passenger list.

Other implemented features also strengthen the ride experience. GPS-based location information allows the app to calculate distance between users and support location-based notifications. Cancellation features allow riders to cancel reservations and drivers to cancel rides before the trip starts. Finally, payment-related features allow riders to pay after a completed ride and allow drivers to confirm whether the payment was received.

Together, these features make HappyRide more than a simple ride listing app. They create a complete coordination flow before, during, and after the trip.

### 📊 Implemented Business Questions Supporting the Value Proposition

The implemented Business Questions add value because they transform user activity into useful insights for decision-making. Instead of showing only basic ride information, the app uses data to help users understand reliability, performance, and demand patterns.

For riders, Business Questions related to driver ratings and driver cancellation odds help them evaluate how reliable a ride offer may be before reserving a seat. For drivers, Business Questions related to rider ratings and rider cancellation odds help them decide which passengers to accept into a trip. This directly supports the platform’s trust-based value proposition.

The telemetry Business Questions also support the technical quality of the app. By comparing response times between Flutter and native Android for core flows such as Login, Create Ride, and Reserve Ride, the team can identify whether latency comes from the frontend or the backend. This helps improve the performance of the most important user interactions.

Other Business Questions help the platform understand broader mobility behavior. For example, identifying peak scheduling hours helps anticipate infrastructure demand, while analyzing frequent routes and driver completion rates can support operational planning and incentive strategies. The vehicle-related Business Question also helps determine whether certain vehicle brands or models are associated with better trip ratings, which could guide future strategies for improving the ride experience.

### 🗂️ Collected Data and Strategic Value

The data collected by HappyRide is valuable because it reflects real user behavior within the carpooling process. The platform can collect information about ride schedules, routes, reservations, cancellations, ratings, vehicle characteristics, payment status, user roles, and ride completion.

This data helps improve the product internally by supporting better recommendations, reliability indicators, and user experience decisions. For example, rating and cancellation data can help identify reliable users, while route and schedule data can reveal mobility demand patterns. Vehicle and trip rating data can also help understand whether the physical ride experience influences user satisfaction.

The data is also useful for future strategic decisions. Aggregated and anonymized information can help the platform understand demand concentration, frequent travel corridors, user engagement, and transportation behavior. This creates value not only for the app experience, but also for possible future partnerships or mobility insights.

### 💰 Revenue Model

HappyRide’s revenue model can be supported by two main opportunities: native advertisements and data monetization.

First, native advertisements can generate revenue without interrupting the user experience. These ads can be placed in natural areas of the app, such as the home page, ride discovery screens, or post-ride sections. Because users interact with the app in mobility-related moments, advertisers could reach student and commuter audiences in a contextual and relevant way.

Second, the platform can generate value through aggregated and anonymized mobility data. Information about frequent routes, peak scheduling hours, cancellation behavior, ride completion, and general mobility patterns can be useful for transportation analysis, student mobility insights, business intelligence, or data-based partnerships. This must be done responsibly, without exposing personal user information.

Additionally, the app’s data can support internal incentive strategies. For example, drivers with high completion rates, strong ratings, and frequent ride offers could be recognized or incentivized to maintain ride supply. This helps protect the marketplace by encouraging reliable drivers to continue offering trips.

### ✅ Final Justification

HappyRide’s value proposition is justified because the implemented features solve practical coordination problems, the Business Questions improve decision-making through data, the collected information creates strategic value, and the revenue model shows how the platform can become financially sustainable.

In summary, HappyRide is a carpooling platform that combines ride coordination, trust signals, location awareness, payment support, and data-driven insights to make shared mobility more reliable, organized, and valuable for riders, drivers, and the platform itself.

---

# 2️⃣ Micro-optimization strategies
## 🤖 Kotlin

## 🧩 Flutter

---

# 3️⃣ Sprint functionalities and Business Questions
## 🚀 Sprint 2
### ⚙️ Functionalities
| Functionality | Title | Platform | Description |
|---|---|---|---|
| **Authentication** | Login | Flutter / Kotlin | Existing users can securely log into the application. This functionality validates user credentials and manages user sessions to control access to the platform. |
| **Sensor Functionality** | Real-Time GPS Location | Flutter / Kotlin | The application uses device GPS sensors to retrieve real-time user coordinates. This functionality supports map visualization, location tracking, and live positioning of riders and drivers during the ride experience. |
| **Type 2 Question Functionality** | Best-Rated Driver Selection | Flutter / Kotlin | The application implements analytical features related to driver ratings. In the ride selection section, riders can view available drivers ordered by their overall rating, allowing them to identify and choose the best-rated drivers before booking a seat. |
| **Type 2 Question Functionality** | Best-Rated Rider Acceptance | Flutter / Kotlin | The application also supports analytical features for drivers. In the ride detail section, where seat requests from riders are displayed, the driver can view rider ratings and identify the best-rated riders before accepting them into the trip. |
| **External Services Integration** | Backend and Maps Integration | Flutter / Kotlin | The application integrates external services such as Supabase for backend, authentication, and database management, and Mapbox for map rendering, geolocation visualization, and route visualization during the ride experience. |
| **Context-Aware Features** | Distance Calculation | Flutter / Kotlin | Based on the real-time location information obtained from the device GPS sensors, the application calculates and displays the approximate distance between the driver and the riders. These distances are automatically updated whenever the users’ location information changes. |
| **Context-Aware Features** | Location-Based Notification | Flutter | Based on the real-time location information reported by the device GPS sensors, the app can display a local notification when the driver and rider are close to each other. This notification informs the rider that the driver is arriving and that they should be ready at the pickup point. |
| **Smart Feature** | Future Travel Rating Recommendation | Flutter / Kotlin | When a rider is about to book a trip with a driver they have never traveled with before, the application displays a confirmation message with a recommendation on whether to proceed with the booking. This recommendation is based on the predicted future travel rating, estimated from the driver’s historical ratings and the rider’s previous rating behavior. |
| **Functional Requirement** | Create Ride Offer | Flutter / Kotlin | Drivers can create a ride offer by entering the necessary trip information, such as departure point, destination, price, departure time, and vehicle. Once created, the ride becomes available in the application so riders can view it. |
| **Functional Requirement** | Reserve Ride | Flutter / Kotlin | Riders can reserve a seat based on the available ride offers displayed in the application. This functionality allows riders to select a ride that matches their route, schedule, and travel preferences. |
| **Functional Requirement** | Select Ride Passengers | Flutter / Kotlin | Before starting the ride, drivers can review the riders who requested a seat and select which passengers will be part of the trip. This functionality allows the driver to define the final passenger list before the ride begins. |

### 📊 Business Questions
| Business Question | Type | Description |
|---|---|---|
| **Is the total end-to-end response time in the Flutter version greater than in the native Android version for the core functionalities of Login, Create Ride, and Reserve Ride?** | **Type 1** | This Business Question helps evaluate the Flutter implementation by determining whether it introduces more latency than the native Android version in the most critical user flows. Its purpose is to identify where performance differences come from, separate frontend delays from backend processing time, and support technical decisions about optimization priorities for the Flutter implementation. |
| **Is the total end-to-end response time in the native Android version greater than in the Flutter version for the core functionalities of Login, Create Ride, and Reserve Ride?** | **Type 1** | This Business Question helps evaluate the native Android implementation by determining whether it introduces more latency than the Flutter version in the most critical user flows. Its purpose is to identify where performance differences come from, separate frontend delays from backend processing time, and support technical decisions about optimization priorities for the native Android implementation. |
| **Which available drivers have the highest overall ratings when a rider is selecting a ride?** | **Type 2** | This Business Question helps riders make better booking decisions by showing which available drivers have the strongest reputation based on their overall rating. Its purpose is to increase trust, improve perceived safety, and help riders choose the most reliable driver before reserving a seat. |
| **Which riders have the highest ratings when requesting a seat in a driver’s trip?** | **Type 2** | This Business Question helps drivers evaluate incoming seat requests by identifying the riders with the best historical ratings. Its purpose is to support safer and more reliable ride acceptance decisions, allowing drivers to prioritize riders with better platform behavior. |
| **On which routes do users most frequently schedule their rides?** | **Type 4** | This Business Question helps identify where ride demand is concentrated by analyzing the most frequently requested routes. Its purpose is to reveal high-demand corridors and transportation patterns, creating potential value for mobility planning, traffic behavior analysis, and data-based partnerships. |
| **Which riders have not completed a trip recently, and how many days have passed since their last completed trip?** | **Type 4** | This Business Question helps detect inactive riders and understand recent engagement patterns in the platform. Its purpose is to identify users who may need reactivation strategies, personalized reminders, or incentives to encourage them to use the service again. |

## 🚀 Sprint 3
### ⚙️ Functionalities
| Functionality | Title | Platform | Description |
|---|---|---|---|
| **Type 2 Question Functionality** | Driver Cancellation Odds in Ride Offer | Flutter / Kotlin | The application displays the probability that a driver may cancel a ride based on historical cancellation behavior. This information is shown inside the ride offer to help riders make a more informed decision before reserving a seat, but it is not used to order or rank the available rides. |
| **Type 2 Question Functionality** | Rider Cancellation Odds in Reservation Request | Flutter / Kotlin | The application displays the probability that a rider may cancel a reservation based on previous cancellation behavior. This information is shown to the driver when reviewing reservation requests, helping the driver evaluate the risk before accepting the rider into the trip. |
| **Functional Requirement** | Cancel Reservation | Flutter / Kotlin | Riders can cancel their reservation before the trip is closed or started. This functionality allows riders to withdraw from a ride they had requested or reserved, while keeping the passenger list and ride availability updated. |
| **Functional Requirement** | Cancel Ride | Flutter / Kotlin | Drivers can cancel a ride they created before the trip is closed or started. This functionality removes or updates the ride offer so riders are informed that the trip will no longer take place. |

> **Important:** In Sprint 3, only a limited number of new user-facing functionalities were developed because the main focus was to strengthen the technical implementation of the Sprint 2 functionalities. The work prioritized fetching, caching, local storage, multithreading, and network connectivity management to improve performance, data availability, and application reliability.

### 📊 Business Questions
| BQ | Type | Description |
|---|---|---|
| **What is the probability that a driver will cancel a ride offer?** | **Type 2** | This Business Question estimates the cancellation odds of a driver based on historical cancellation behavior. Its purpose is to show riders the risk of cancellation inside the ride offer, helping them make a more informed decision before reserving a seat. This result is only displayed as additional information and is not used to rank or order ride offers. |
| **What is the probability that a rider will cancel a reservation request?** | **Type 2** | This Business Question estimates the cancellation odds of a rider based on previous reservation cancellation behavior. Its purpose is to give drivers additional context when reviewing seat requests, helping them evaluate the risk of accepting a rider before confirming them as part of the trip. |
| **What is my current performance in the app as a passenger or driver based on my overall rating and cancellation rate?** | **Type 2** | This Business Question allows users to view their current performance metrics inside the application. Its purpose is to show each user their overall rating and cancellation rate, either as a passenger or as a driver, so they can understand how they are currently perceived and evaluated within the platform. |
| **At what times do users most frequently schedule their rides?** | **Type 3** | This Business Question helps anticipate peak scheduling hours in the platform. Its purpose is to identify the time periods with the highest ride scheduling activity so the system can be prepared for demand peaks and reduce the risk of infrastructure overload or service degradation. |
| **Which drivers have the highest ride completion rate and the highest total number of offers?** | **Type 4** | This Business Question identifies the drivers who generate the most ride availability and successfully complete the highest proportion of their offers. Its purpose is to recognize reliable and active drivers, support incentive strategies, and prevent the platform’s ride offer supply from decreasing over time. |

## 🚀 Sprint 4
### ⚙️ Functionalities
| Functional Requirement | Title | Platform | Description |
|---|---|---|---|
| **Authentication** | Sign Up | Flutter / Kotlin | New users can create an account in the application by entering the required registration information. This functionality allows users to be created in the platform and prepares their profile to access the app according to their selected role. |
| **Functional Requirement** | Role Creation | Flutter / Kotlin | Users can select the role they will have in the application. If the user registers only as a rider, no additional information is required. If the user also registers as a driver, the app allows them to add the payment methods they can receive for completed rides and register the vehicles they will use to offer trips. |
| **Functional Requirement** | Rate Driver After Ride | Flutter / Kotlin | Riders can rate the driver after completing a trip. This functionality allows the platform to collect feedback about the driver’s performance and update the driver’s reputation based on the ride experience. |
| **Functional Requirement** | Rate Riders After Ride | Flutter / Kotlin | Drivers can rate the riders who participated in a completed trip. This functionality allows the platform to collect feedback about passenger behavior and update rider reputation based on the driver’s experience during the ride. |
| **Functional Requirement** | Pay Completed Ride | Flutter / Kotlin | Riders can pay for a completed ride using one of the payment methods registered by the driver. This functionality allows the rider to select how they will pay once the trip has finished. |
| **Functional Requirement** | Confirm Ride Payment | Flutter / Kotlin | After the rider indicates that the payment has been made, the driver can confirm whether the payment was received. If the payment was received, the driver can mark it as confirmed; otherwise, the driver can indicate that the payment has not arrived. |

### 📊 Business Questions
| BQ | Type | Description |
|---|---|---|
| **Are certain vehicle types, based on brand and model, associated with significant variations in trip ratings across the platform, and how strong is this relationship?** | **Type 4** | This Business Question helps determine whether vehicle brand and model have a meaningful relationship with the ratings received after trips. If the relationship is significant, the results can support strategies to promote higher-rated vehicle types within the app or highlight them more effectively in ride offers. If the relationship is weak or not significant, the results can help redirect improvement efforts toward other factors that may have greater impact on trip ratings, such as driver behavior, punctuality, route quality, or passenger experience. |

---

# 4️⃣ Design Details and Strategies
## 🤖 Kotlin

### 📝 Registration Draft Persistence

#### 🌐 Eventual Connectivity Strategy

The registration flow implements connectivity-aware behaviors using `NetworkHelper` to verify network availability before attempting remote authentication or account creation requests.

This avoids failed submissions, repeated requests, and inconsistent registration states under unstable connectivity conditions.

Additionally, partially completed registration information is preserved locally, preventing the “lost content” problem when users leave the screen, close the app, or temporarily lose connectivity.

| Relevant Component | Purpose |
|---|---|
| `NetworkHelper` | Verifies network availability before remote registration or authentication requests. |
| `RegisterViewModel` | Manages registration state and coordinates the registration flow. |
| `AuthRepository` | Handles authentication and account creation logic. |

#### 💾 Local Storage Strategy

HappyRide implements local draft persistence using `RegisterDraftManager`, which internally uses `SharedPreferences` to store temporary registration form data such as user information and selected zones.

This strategy avoids user frustration caused by re-entering information after interruptions and improves fault tolerance during long registration flows.

| Relevant Component | Purpose |
|---|---|
| `RegisterDraftManager` | Stores and restores temporary registration draft data. |
| `RegisterViewModel` | Uses the saved draft data to preserve registration screen state. |
| `SharedPreferences` | Provides local persistent storage for temporary registration information. |

```kotlin
val registerDraftManager = remember { RegisterDraftManager(this) }
```

#### 🧵 Multi-threading Strategy

The registration flow uses Kotlin coroutines to execute authentication and registration requests asynchronously without blocking the main UI thread.

Operations are executed through `viewModelScope` and repository suspend functions, while network operations run on `Dispatchers.IO`.

| Element | Implementation |
|---|---|
| Scope | `viewModelScope` |
| Dispatcher | `Dispatchers.IO` |
| Behavior | Asynchronous |

This prevents GUI lag, blocked screens, and ANRs during authentication operations.

| Relevant Component | Purpose |
|---|---|
| Coroutines | Enable asynchronous execution of registration operations. |
| `AuthRepository` | Executes authentication and registration operations. |
| `AuthService` | Handles remote authentication service calls. |
| `RegisterViewModel` | Launches registration operations without blocking the UI. |

---

### 🚗 Reservation Management

#### 🌐 Eventual Connectivity Strategy

The reservation flow uses connectivity-aware repositories to avoid failed reservation requests and improve responsiveness under unstable network conditions.

Repositories centralize network checks before remote operations, helping avoid stuck loading states, repeated failed requests, and non-informative errors.

| Relevant Component | Purpose |
|---|---|
| `NetworkHelper` | Checks network availability before reservation-related requests. |
| `TripRepository` | Centralizes ride and reservation operations. |
| Reservation-related services | Execute remote reservation operations. |

#### 🧵 Multi-threading Strategy

Reservation operations execute asynchronously using Kotlin coroutines to prevent UI freezing during reservation creation, ride loading, and synchronization operations.

Repository suspend functions run network operations on background threads using `Dispatchers.IO`.

| Element | Implementation |
|---|---|
| Scope | `viewModelScope` |
| Dispatcher | `Dispatchers.IO` |
| Behavior | Asynchronous |

This improves UI responsiveness and prevents blocked application states during ride interactions.

| Relevant Component | Purpose |
|---|---|
| Coroutines | Enable asynchronous execution of reservation operations. |
| `TripRepository` | Handles ride and reservation data operations. |
| `TripService` | Performs remote trip-related service calls. |
| `viewModelScope` | Launches background operations from the ViewModel layer. |

---

### 🎨 Theme Customization Settings

#### 💾 Local Storage Strategy

Theme preferences are stored locally using `SessionManager` and `SharedPreferences`, allowing users to preserve dark mode and light mode settings across sessions and application restarts.

This improves personalization and accessibility while avoiding repeated configuration changes after reopening the app.

| Relevant Component | Purpose |
|---|---|
| `SessionManager` | Stores and retrieves theme preferences. |
| Theme state management | Controls the active theme state in the UI. |
| `SharedPreferences` | Persists theme preferences locally. |

```kotlin
var darkThemeEnabled by remember {
    mutableStateOf(sessionManager.isDarkModeEnabled())
}
```

#### 🧵 Multi-threading Strategy

Theme updates are managed reactively using Compose state management without blocking UI rendering.

| Element | Implementation |
|---|---|
| Scope | Compose state lifecycle |
| Dispatcher | Main thread |
| Behavior | Synchronous reactive updates |

| Relevant Component | Purpose |
|---|---|
| `mutableStateOf` | Stores the reactive theme state. |
| `remember` | Preserves theme state during recomposition. |
| Compose state management | Updates the UI when the theme preference changes. |

---

### 🔐 Global Session and Cache Management

#### 🌐 Eventual Connectivity Strategy

HappyRide implements a global session expiration mechanism using `SessionEvents` and Kotlin Flows to safely handle invalid or expired authentication sessions.

When a session expires, the application clears all user-related local state and redirects the user to the authentication flow.

This prevents unauthorized cached state, stale data, inconsistent UI states, and invalid authenticated requests.

| Relevant Component | Purpose |
|---|---|
| `SessionEvents` | Emits session expiration events. |
| `SessionManager` | Clears stored tokens and user identifiers. |
| `MainActivity` | Observes global session expiration behavior. |
| Navigation Compose | Redirects the user to the authentication flow. |

```kotlin
SessionEvents.onSessionExpired.collect {
    sessionManager.clearToken()
    sessionManager.clearUserId()
    TripMemoryCache.clear()
    localStorageManager.clearTripState()
}
```

#### 💾 Local Storage Strategy

User authentication tokens, identifiers, and theme preferences are persisted locally through `SessionManager`, which internally uses `SharedPreferences`.

This avoids forcing users to repeatedly authenticate after application restarts and preserves user-specific configuration.

| Relevant Component | Purpose |
|---|---|
| `SessionManager` | Manages stored session and user preference data. |
| `SharedPreferences` | Persists authentication tokens, user identifiers, and theme preferences locally. |

#### ⚡ Caching Strategy

The application implements an in-memory cache using `TripMemoryCache` to temporarily store trip-related data and reduce repetitive network requests.

The cache follows a session-based invalidation strategy and is automatically cleared when the session expires to avoid stale or unauthorized cached data.

| Cache Aspect | Implementation |
|---|---|
| Cache structure | Singleton in-memory cache |
| Invalidation | Explicit `TripMemoryCache.clear()` |

This improves perceived responsiveness and reduces loading times during navigation and intermittent connectivity scenarios.

| Relevant Component | Purpose |
|---|---|
| `TripMemoryCache` | Temporarily stores trip-related data in memory. |
| Local temporary state preservation | Helps preserve temporary trip state during navigation and intermittent connectivity scenarios. |

#### 🧵 Multi-threading Strategy

Session event handling is implemented using Kotlin Flows, coroutines, and `LaunchedEffect` to process asynchronous events safely without blocking the UI thread.

| Element | Implementation |
|---|---|
| Scope | `LaunchedEffect` |
| Dispatcher | Main thread |
| Behavior | Asynchronous event handling |

This prevents blocked applications, inconsistent UI updates, and lifecycle-related memory leaks.

| Relevant Component | Purpose |
|---|---|
| `LaunchedEffect` | Collects session events safely within the Compose lifecycle. |
| Kotlin Flow | Emits asynchronous session expiration events. |
| Coroutines | Handles event collection asynchronously. |
| `SessionEvents` | Provides the global session expiration event stream. |

```kotlin
LaunchedEffect(Unit) {
    SessionEvents.onSessionExpired.collect {
        navController.navigate("welcome") {
            popUpTo(0) { inclusive = true }
        }
    }
}
```
---

## 🧩 Flutter

# 5️⃣ Ethics Video





