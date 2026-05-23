# 4️⃣ Design Details and Strategies

## Registration Draft Persistence

### Eventual connectivity strategy
The registration flow implements connectivity-aware behaviors using `NetworkHelper` to verify network availability before attempting remote authentication or account creation requests. This avoids failed submissions, repeated requests, and inconsistent registration states under unstable connectivity conditions.

Additionally, partially completed registration information is preserved locally, preventing the “lost content” problem when users leave the screen, close the app, or temporarily lose connectivity.

Relevant components:
- `NetworkHelper`
- `RegisterViewModel`
- `AuthRepository`

### Local storage strategy
HappyRide implements local draft persistence using `RegisterDraftManager`, which internally uses `SharedPreferences` to store temporary registration form data such as user information and selected zones.

This strategy avoids user frustration caused by re-entering information after interruptions and improves fault tolerance during long registration flows.

Relevant components:
- `RegisterDraftManager`
- `RegisterViewModel`
- `SharedPreferences`

Example:
```kotlin
val registerDraftManager = remember { RegisterDraftManager(this) }
```

### Multi-threading strategy
The registration flow uses Kotlin coroutines to execute authentication and registration requests asynchronously without blocking the main UI thread.

Operations are executed through `viewModelScope` and repository suspend functions, while network operations run on `Dispatchers.IO`.

- Scope: `viewModelScope`
- Dispatcher: `Dispatchers.IO`
- Behavior: Asynchronous

This prevents GUI lag, blocked screens, and ANRs during authentication operations.

Relevant components:
- Coroutines
- `AuthRepository`
- `AuthService`
- `RegisterViewModel`



## Reservation Management

### Eventual connectivity strategy
The reservation flow uses connectivity-aware repositories to avoid failed reservation requests and improve responsiveness under unstable network conditions.

Repositories centralize network checks before remote operations, helping avoid stuck loading states, repeated failed requests, and non-informative errors.

Relevant components:
- `NetworkHelper`
- `TripRepository`
- Reservation-related services

### Multi-threading strategy
Reservation operations execute asynchronously using Kotlin coroutines to prevent UI freezing during reservation creation, ride loading, and synchronization operations.

Repository suspend functions run network operations on background threads using `Dispatchers.IO`.

- Scope: `viewModelScope`
- Dispatcher: `Dispatchers.IO`
- Behavior: Asynchronous

This improves UI responsiveness and prevents blocked application states during ride interactions.

Relevant components:
- Coroutines
- `TripRepository`
- `TripService`
- `viewModelScope`


## Theme Customization Settings

### Local storage strategy
Theme preferences are stored locally using `SessionManager` and `SharedPreferences`, allowing users to preserve dark mode and light mode settings across sessions and application restarts.

This improves personalization and accessibility while avoiding repeated configuration changes after reopening the app.

Relevant components:
- `SessionManager`
- Theme state management
- `SharedPreferences`

Example:
```kotlin
var darkThemeEnabled by remember {
    mutableStateOf(sessionManager.isDarkModeEnabled())
}
```

### Multi-threading strategy
Theme updates are managed reactively using Compose state management without blocking UI rendering.

- Scope: Compose state lifecycle
- Dispatcher: Main thread
- Behavior: Synchronous reactive updates

Relevant components:
- `mutableStateOf`
- `remember`
- Compose state management

## Create Ride
### Eventual connectivity strategy
The Create Ride flow implements connectivity-aware behavior to prevent failed submissions and ensure consistency when network conditions are unstable.

When the user attempts to publish a ride without internet connectivity, the UI enters a blocked state that prevents further interactions. This avoids inconsistent submissions and ensures the user is aware that the operation cannot be completed immediately.

If connectivity is lost during form completion, the application does not discard user input. Instead, the current state of the form is preserved and stored locally so the user can retry the operation later without losing progress.

Relevant components:

- `NetworkHelper`
- `CreateRideViewModel`
- `CreateRideScreen`

### Local caching strategy

The Create Ride form uses an in-memory singleton cache implemented through CacheManager, which stores the current form state inside an ArrayMap.

This allows users to freely navigate between different screens within the app without losing partially completed ride creation data. The cache is lightweight, fast, and scoped to the current application session.

However, since in-memory storage is volatile, the cache is complemented with persistent local storage to ensure durability across application restarts.

Relevant components:

- `CacheManager`
- `ArrayMap`
- `CreateRideViewModel`

### Local storage strategy

To ensure persistence beyond the application lifecycle, the Create Ride flow uses LocalStorageManager, which stores form data in app-specific internal storage files.

This guarantees that even if the application is closed or terminated by the system, the user’s partially completed ride creation form can be restored when returning to the app.

This strategy is particularly important for long or multi-step forms, reducing data loss and improving user experience during interrupted sessions.

Relevant components:
- `LocalStorageManager`
- `App-specific files internal storage`
- `CreateRideViewModel`

### Multi-threading strategy

Create Ride operations use Kotlin coroutines to ensure that form persistence and submission logic do not block the main UI thread.

Form saving operations to local storage are executed asynchronously, while UI state updates remain responsive and immediate. Network-related publish operations are executed on Dispatchers.IO through repository suspend functions.

- Scope: `viewModelScope`
- Dispatcher: `Dispatchers.IO`
- Behavior: `Asynchronous execution with reactive UI updates`

This prevents UI freezing during form submission attempts and ensures smooth interaction even under unstable connectivity conditions.

Relevant components:

- `Coroutines`
- `CreateRideViewModel`
- `LocalStorageManager`
- `CacheManager`
- `NetworkHelper`

## Payments

### Eventual connectivity strategy  
The Payments feature implements a connectivity-aware design to ensure that users can still access recently available payment information even under unstable or absent network conditions.

When there is no internet connection, the application retrieves and displays the most recently available payment data from the in-memory cache. This cached state is built using `MutableList` and `MutableMap` structures, allowing fast read access and lightweight state management.

In these scenarios, the user is explicitly informed that the displayed information corresponds to the last successfully saved state, ensuring transparency and preventing confusion regarding data freshness.

If the application is opened while offline after being previously closed, the system falls back to persistent local storage. This guarantees that payment-related information is still available even across full application restarts without connectivity.

Relevant components:  
- `NetworkHelper`  
- `PaymentViewModel`  
- `PaymentRepository`  
- `MutableList` / `MutableMap`

---

### Caching strategy  
The Payments feature uses an in-memory caching layer to temporarily store payment data during the user session. This cache is implemented using `MutableList` and `MutableMap`, enabling efficient retrieval of recently accessed or previously loaded payment records.

The cache acts as the first source of truth when network access is unavailable, reducing perceived latency and ensuring continuity of the user experience during offline or degraded connectivity states.

Relevant components:  
- In-memory cache  
- `MutableList`  
- `MutableMap`  
- `PaymentRepository`

---

### Local storage strategy  
To ensure persistence beyond the application lifecycle, the Payments feature stores payment data in app-specific internal storage files.

This is handled through a local storage manager responsible for serializing and retrieving payment-related data when the application is restarted without internet connectivity. This ensures that users always have access to the most recently saved payment state, even after full termination of the app.

Relevant components:  
- `LocalStorageManager`  
- App-specific internal files  
- `PaymentRepository`  
- `PaymentViewModel`

---

### Multi-threading strategy  
All payment-related backend operations are executed asynchronously using Kotlin coroutines with `Dispatchers.IO`, ensuring that network requests do not block the main UI thread.

Cache reads and local storage operations are lightweight and executed on the main thread when safe, while remote calls are delegated to background threads through repository-level suspend functions.

- Scope: `viewModelScope`  
- Dispatcher: `Dispatchers.IO`  
- Behavior: Asynchronous execution with reactive UI updates  

This design prevents UI freezing during payment retrieval, synchronization, and offline fallback handling.

Relevant components:  
- Coroutines  
- `PaymentViewModel`  
- `PaymentRepository`  
- `LocalStorageManager`  
- `NetworkHelper`

## Global Session and Cache Management

### Eventual connectivity strategy
HappyRide implements a global session expiration mechanism using `SessionEvents` and Kotlin Flows to safely handle invalid or expired authentication sessions.

When a session expires, the application clears all user-related local state and redirects the user to the authentication flow. This prevents unauthorized cached state, stale data, inconsistent UI states, and invalid authenticated requests.

Relevant components:
- `SessionEvents`
- `SessionManager`
- `MainActivity`
- Navigation Compose

Example:
```kotlin
SessionEvents.onSessionExpired.collect {
    sessionManager.clearToken()
    sessionManager.clearUserId()
    TripMemoryCache.clear()
    localStorageManager.clearTripState()
}
```

### Local storage strategy
User authentication tokens, identifiers, and theme preferences are persisted locally through `SessionManager`, which internally uses `SharedPreferences`.

This avoids forcing users to repeatedly authenticate after application restarts and preserves user-specific configuration.

Relevant components:
- `SessionManager`
- `SharedPreferences`

### Caching strategy
The application implements an in-memory cache using `TripMemoryCache` to temporarily store trip-related data and reduce repetitive network requests.

The cache follows a session-based invalidation strategy and is automatically cleared when the session expires to avoid stale or unauthorized cached data.

- Cache structure: Singleton in-memory cache
- Invalidation: Explicit `TripMemoryCache.clear()`

This improves perceived responsiveness and reduces loading times during navigation and intermittent connectivity scenarios.

Relevant components:
- `TripMemoryCache`
- Local temporary state preservation

### Multi-threading strategy
Session event handling is implemented using Kotlin Flows, coroutines, and `LaunchedEffect` to process asynchronous events safely without blocking the UI thread.

- Scope: `LaunchedEffect`
- Dispatcher: Main thread
- Behavior: Asynchronous event handling

This prevents blocked applications, inconsistent UI updates, and lifecycle-related memory leaks.

Relevant components:
- `LaunchedEffect`
- Kotlin Flow
- Coroutines
- `SessionEvents`

Example:
```kotlin
LaunchedEffect(Unit) {
    SessionEvents.onSessionExpired.collect {
        navController.navigate("welcome") {
            popUpTo(0) { inclusive = true }
        }
    }
}
```