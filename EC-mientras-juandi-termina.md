# 4️⃣ Design Details and Strategies
## 🧩 Kotlin

### 📝 Registration Draft Persistence

#### 🌐 Eventual Connectivity Strategy

The registration flow implements connectivity-aware behaviors using `NetworkHelper` to verify network availability before attempting remote authentication or account creation requests.

This avoids failed submissions, repeated requests, and inconsistent registration states under unstable connectivity conditions.

Additionally, partially completed registration information is preserved locally, preventing the "lost content" problem when users leave the screen, close the app, or temporarily lose connectivity.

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

### 🏠 Home

#### 🌐 Eventual Connectivity Strategy

The Home screen implements connectivity-aware behavior using `NetworkHelper` to observe real network changes and validate internet availability before loading or interacting with ride data.

When the device goes offline, `applyOfflineState()` clears the rides feed and recommendations, and blocks any actions that require backend access. Unlike the Trips screen, Home does not restore cached rides when offline — it displays an explicit no-connection state instead.

When connectivity is restored, `handleNetworkState(true)` clears the offline flag and triggers `loadRides()` to refresh the feed from the backend.

| Relevant Component | Purpose |
|---|---|
| `NetworkHelper` | Observes network changes and validates real internet using `NET_CAPABILITY_VALIDATED`. |
| `HomeViewModel` | Reacts to connectivity changes via `observeNetworkChanges()` and `handleNetworkState()`. |
| `applyOfflineState()` | Clears rides, recommendations and marks `isOffline = true`. |
| `HomeScreen` | Displays `OfflineStateView` when `uiState.isOffline` is true. |

```kotlin
private fun handleNetworkState(hasInternet: Boolean) {
    if (!hasInternet) {
        applyOfflineState()
        lastConnectionState = false
        return
    }

    if (uiState.isOffline || lastConnectionState != true) {
        uiState = uiState.copy(isOffline = false, errorMessage = "")
        lastConnectionState = true
        loadRides()
    } else {
        uiState = uiState.copy(isOffline = false, errorMessage = "")
    }
}
```

#### 🧵 Multi-threading Strategy

Home loads its data asynchronously using Kotlin coroutines to avoid blocking the main UI thread. Independent data sources — vehicles, zones, and rides — are fetched concurrently using `async` and `await`. Ride recommendations are also loaded in parallel per ride using `async` and `awaitAll()`.

All network operations run on `Dispatchers.IO` through `withContext`, while `uiState` updates happen on the main thread so Compose can react to them.

| Element | Implementation |
|---|---|
| Scope | `viewModelScope` |
| Dispatcher | `Dispatchers.IO` |
| Behavior | Asynchronous with parallel data loading |

| Relevant Component | Purpose |
|---|---|
| `viewModelScope` | Ties coroutine lifecycle to the ViewModel. |
| `Dispatchers.IO` | Moves network and repository calls off the main thread. |
| `loadHomeDataInParallel()` | Fetches vehicles, zones and rides concurrently using `async`. |
| `loadRecommendationsForRides()` | Fetches per-ride recommendations concurrently using `async` and `awaitAll()`. |
| `HomeViewModel` | Launches background operations and updates `uiState` reactively. |

```kotlin
viewModelScope.launch {
    val homeData = withContext(Dispatchers.IO) {
        loadHomeDataInParallel(token)
    }

    withContext(Dispatchers.IO) {
        resolveCurrentUserFromToken(token)
    }
}
```

```kotlin
private suspend fun loadHomeDataInParallel(token: String): HomeDataResult = coroutineScope {
    val vehiclesJob = async { vehicleRepository.getUserVehicles() }
    val zonesJob    = async { zoneRepository.getZones() }
    val ridesJob    = async { ridesRepository.getRides(token) }

    HomeDataResult(
        rides    = ridesJob.await(),
        zones    = zonesJob.await(),
        vehicles = vehiclesJob.await(),
        isDriver = vehiclesJob.await().isNotEmpty()
    )
}
```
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

### 🛣️ Create Ride

#### 🌐 Eventual Connectivity Strategy

The Create Ride flow implements connectivity-aware behavior to prevent failed submissions and ensure consistency when network conditions are unstable.

When the user attempts to publish a ride without internet connectivity, the UI enters a blocked state that prevents further interactions. This avoids inconsistent submissions and ensures the user is aware that the operation cannot be completed immediately.

If connectivity is lost during form completion, the application does not discard user input. Instead, the current state of the form is preserved and stored locally so the user can retry the operation later without losing progress.

| Relevant Component | Purpose |
|---|---|
| `NetworkHelper` | Verifies connectivity before ride creation submissions. |
| `CreateRideViewModel` | Manages form state and coordinates connectivity-aware behavior. |
| `CreateRideScreen` | Enters a blocked UI state when connectivity is unavailable. |

#### ⚡ Local Caching Strategy

The Create Ride form uses an in-memory singleton cache implemented through `CacheManager`, which stores the current form state inside an `ArrayMap`.

This allows users to freely navigate between different screens within the app without losing partially completed ride creation data. The cache is lightweight, fast, and scoped to the current application session.

However, since in-memory storage is volatile, the cache is complemented with persistent local storage to ensure durability across application restarts.

| Relevant Component | Purpose |
|---|---|
| `CacheManager` | Stores current form state in memory using a singleton cache. |
| `ArrayMap` | Provides lightweight key-value storage for form fields. |
| `CreateRideViewModel` | Reads and writes form state to and from the cache. |

#### 💾 Local Storage Strategy

To ensure persistence beyond the application lifecycle, the Create Ride flow uses `LocalStorageManager`, which stores form data in app-specific internal storage files.

This guarantees that even if the application is closed or terminated by the system, the user's partially completed ride creation form can be restored when returning to the app.

This strategy is particularly important for long or multi-step forms, reducing data loss and improving user experience during interrupted sessions.

| Relevant Component | Purpose |
|---|---|
| `LocalStorageManager` | Serializes and persists form data to internal storage. |
| App-specific files internal storage | Provides durable storage for form state across restarts. |
| `CreateRideViewModel` | Coordinates form restoration from local storage. |

#### 🧵 Multi-threading Strategy

Create Ride operations use Kotlin coroutines to ensure that form persistence and submission logic do not block the main UI thread.

Form saving operations to local storage are executed asynchronously, while UI state updates remain responsive and immediate. Network-related publish operations are executed on `Dispatchers.IO` through repository suspend functions.

| Element | Implementation |
|---|---|
| Scope | `viewModelScope` |
| Dispatcher | `Dispatchers.IO` |
| Behavior | Asynchronous execution with reactive UI updates |

This prevents UI freezing during form submission attempts and ensures smooth interaction even under unstable connectivity conditions.

| Relevant Component | Purpose |
|---|---|
| Coroutines | Enable asynchronous execution of form and submission operations. |
| `CreateRideViewModel` | Launches background operations without blocking the UI. |
| `LocalStorageManager` | Persists form data asynchronously. |
| `CacheManager` | Manages in-memory form state during the session. |
| `NetworkHelper` | Checks connectivity before remote submission attempts. |

---

### 💳 Payments

#### 🌐 Eventual Connectivity Strategy

The Payments feature implements a connectivity-aware design to ensure that users can still access recently available payment information even under unstable or absent network conditions.

When there is no internet connection, the application retrieves and displays the most recently available payment data from the in-memory cache. This cached state is built using `MutableList` and `MutableMap` structures, allowing fast read access and lightweight state management.

In these scenarios, the user is explicitly informed that the displayed information corresponds to the last successfully saved state, ensuring transparency and preventing confusion regarding data freshness.

If the application is opened while offline after being previously closed, the system falls back to persistent local storage. This guarantees that payment-related information is still available even across full application restarts without connectivity.

| Relevant Component | Purpose |
|---|---|
| `NetworkHelper` | Checks connectivity before payment data retrieval. |
| `PaymentViewModel` | Manages payment state and coordinates offline fallback behavior. |
| `PaymentRepository` | Orchestrates data retrieval from cache or local storage. |
| `MutableList` / `MutableMap` | Provides lightweight in-memory structures for cached payment data. |

#### ⚡ Caching Strategy

The Payments feature uses an in-memory caching layer to temporarily store payment data during the user session. This cache is implemented using `MutableList` and `MutableMap`, enabling efficient retrieval of recently accessed or previously loaded payment records.

The cache acts as the first source of truth when network access is unavailable, reducing perceived latency and ensuring continuity of the user experience during offline or degraded connectivity states.

| Relevant Component | Purpose |
|---|---|
| In-memory cache | Temporarily stores payment data for fast access. |
| `MutableList` | Stores ordered payment records in memory. |
| `MutableMap` | Provides key-based access to cached payment entries. |
| `PaymentRepository` | Reads from and writes to the in-memory cache. |

#### 💾 Local Storage Strategy

To ensure persistence beyond the application lifecycle, the Payments feature stores payment data in app-specific internal storage files.

This is handled through a local storage manager responsible for serializing and retrieving payment-related data when the application is restarted without internet connectivity. This ensures that users always have access to the most recently saved payment state, even after full termination of the app.

| Relevant Component | Purpose |
|---|---|
| `LocalStorageManager` | Serializes and retrieves payment data from internal storage. |
| App-specific internal files | Provides durable storage for payment state across restarts. |
| `PaymentRepository` | Coordinates local storage reads and writes. |
| `PaymentViewModel` | Triggers storage operations based on connectivity state. |

#### 🧵 Multi-threading Strategy

All payment-related backend operations are executed asynchronously using Kotlin coroutines with `Dispatchers.IO`, ensuring that network requests do not block the main UI thread.

Cache reads and local storage operations are lightweight and executed on the main thread when safe, while remote calls are delegated to background threads through repository-level suspend functions.

| Element | Implementation |
|---|---|
| Scope | `viewModelScope` |
| Dispatcher | `Dispatchers.IO` |
| Behavior | Asynchronous execution with reactive UI updates |

This design prevents UI freezing during payment retrieval, synchronization, and offline fallback handling.

| Relevant Component | Purpose |
|---|---|
| Coroutines | Enable asynchronous execution of payment operations. |
| `PaymentViewModel` | Launches background operations from the ViewModel layer. |
| `PaymentRepository` | Executes remote and local payment data operations. |
| `LocalStorageManager` | Handles persistent storage operations asynchronously. |
| `NetworkHelper` | Checks connectivity before remote payment requests. |

---

### 🔐 Global Session and Cache Management

#### 🌐 Eventual Connectivity Strategy

HappyRide implements a global session expiration mechanism using `SessionEvents` and Kotlin Flows to safely handle invalid or expired authentication sessions.

When a session expires, the application clears all user-related local state and redirects the user to the authentication flow. This prevents unauthorized cached state, stale data, inconsistent UI states, and invalid authenticated requests.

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

## 🧩 Flutter