# Profiling and Micro-Optimization Analysis

## Overview

For this sprint, we used **Android Studio Profiler - View Live Telemetry** to evaluate the performance of the HappyRide Android app on a real device. The main goal was to identify expensive moments in the app, apply small and safe micro-optimizations, and compare the behavior before and after the changes.

The profiling focused on two important flows:

1. **Scenario 1 - Rider reserves a ride**
2. **Scenario 2 - Driver creates and manages a ride**

These scenarios were selected because they include the most relevant parts of the app: Home, ride loading, reservations, TripScreen, maps, active trips, ratings, local storage, cache, and eventual connectivity.

---

# 1. Profiling Scenarios

## 1.1 Scenario 1 - Rider reserves a ride

This scenario analyzes the app behavior when a rider enters Home, checks available rides, makes a reservation, and then opens the Trips screen.

**Flow:**

1. The user logs in and enters Home.
2. The user opens Trips and returns to Home.
3. The user reserves an available ride.
4. The user opens Trips again to check the reservation.

---

## 1.2 Scenario 2 - Driver creates and manages a ride

This scenario analyzes the app behavior when a driver creates a ride, manages reservations, starts the ride, finishes it, and completes the rating flow.

**Flow:**

1. The user logs in and enters Home.
2. The user opens the Create Ride screen.
3. The user creates a new ride.
4. The app redirects to Trips.
5. The driver manages reservations.
6. The driver starts and finishes the ride.
7. The rating flow is completed.

---

# 2. Profiling Before Micro-Optimizations

## 2.1 Scenario 1 - Rider reserves a ride

### Figure 1.1 - Home baseline before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/db3f965b-9397-44b7-9d80-753979fdfbef">
    <img src="https://github.com/user-attachments/assets/db3f965b-9397-44b7-9d80-753979fdfbef" alt="Scenario 1.1 - Home baseline before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the Home screen after login. CPU usage is moderate and memory is stable, so this point was used as the baseline before starting the reservation flow.

---

### Figure 1.2 - Opening Trips before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/9764d669-4015-4169-b934-7b1a7f88b199">
    <img src="https://github.com/user-attachments/assets/9764d669-4015-4169-b934-7b1a7f88b199" alt="Scenario 1.2 - Opening Trips before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the user opening the Trips screen and returning to Home. The CPU graph increases because the app loads trip state, reservation information, local data, and UI components.

---

### Figure 1.3 - Reservation and Trips screen before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/030d87b9-ef1c-4f9e-8f2b-cf70467311a7">
    <img src="https://github.com/user-attachments/assets/030d87b9-ef1c-4f9e-8f2b-cf70467311a7" alt="Scenario 1.3 - Reservation and Trips before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the app after making a reservation and entering Trips. Memory usage increases significantly. The total memory is around **426.3 MB**, and the **Graphics** category is close to **135.3 MB**. This suggested that the Trips screen was loading expensive visual components, especially the map, too early.

---

## 2.2 Scenario 2 - Driver creates and manages a ride

### Figure 2.1 - Home baseline before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/92e4eee9-3381-434e-8193-8eee51173230">
    <img src="https://github.com/user-attachments/assets/92e4eee9-3381-434e-8193-8eee51173230" alt="Scenario 2.1 - Home baseline before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the Home screen at the beginning of the driver flow. It was used as the baseline before creating and managing a ride.

---

### Figure 2.2 - Create Ride screen before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/53e580a6-733b-497a-b91a-873ac581c726">
    <img src="https://github.com/user-attachments/assets/53e580a6-733b-497a-b91a-873ac581c726" alt="Scenario 2.2 - Create Ride before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the user entering the Create Ride screen. CPU and memory activity increase because the app loads the form and prepares the ride creation flow.

---

### Figure 2.3 - Driver trip management before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/26759ee9-f14a-4981-97ce-59e1357a0919">
    <img src="https://github.com/user-attachments/assets/26759ee9-f14a-4981-97ce-59e1357a0919" alt="Scenario 2.3 - Driver trip management before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the driver managing an active trip. This is one of the most expensive moments because the screen loads active trip data, reservations, location information, state changes, and UI components. The selected point shows around **385.4 MB total memory** and around **105.6 MB Graphics**.

---

### Figure 2.4 - Finish ride and rating flow before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/aa72e06e-2f6c-440e-b88a-ea85fc022ce8">
    <img src="https://github.com/user-attachments/assets/aa72e06e-2f6c-440e-b88a-ea85fc022ce8" alt="Scenario 2.4 - Finish ride and rating before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the app after finishing the ride and entering the rating flow. The app performs backend updates, rating state management, local storage updates, and UI refreshes.

---

### Figure 2.5 - Rating card cleanup before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/add08b5d-119a-45b9-ac90-6f259869faa7">
    <img src="https://github.com/user-attachments/assets/add08b5d-119a-45b9-ac90-6f259869faa7" alt="Scenario 2.5 - Rating card cleanup before optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the final part of the driver flow. Memory decreases after the rating/card flow finishes, but the previous implementation still loaded some heavy visual elements earlier in the Trips screen.

---

# 3. Implemented Micro-Optimizations

## 3.1 Backend filtering for upcoming offered rides

**Files modified:**

- `RidesApi.kt`
- `RidesService.kt`
- `RidesRepository.kt`
- `HomeViewModel.kt`

### Problem

Before the optimization, Home could receive more rides than necessary and then filter them locally. This increased network payload, JSON parsing, local filtering, and UI processing.

### Solution

A new backend query was added to load only relevant rides from Supabase:

- `state == OFERTADO`
- `date > today`
- or `date == today && departure_time >= current time`

This prevents the app from receiving old rides, cancelled rides, finished rides, or rides that are no longer useful for Home.

### Code snippet

```kotlin
@GET("rest/v1/rides")
suspend fun getUpcomingOfferedRides(
    @Header("Authorization") token: String,
    @Header("apikey") apiKey: String,
    @Query("select") select: String,
    @Query("order") order: String,
    @Query("state") state: String = "eq.OFERTADO",
    @Query("or", encoded = true) dateFilter: String
): Response<List<RideDto>>
```

```kotlin
val today = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault()).format(Date())
val nowTime = SimpleDateFormat("HH:mm", Locale.getDefault()).format(Date())
val dateFilter = "(date.gt.$today,and(date.eq.$today,departure_time.gte.$nowTime))"
```

### Result

Home now receives fewer rides directly from the backend. This reduces unnecessary data loading, JSON parsing, and local processing before rendering the list.

---

## 3.2 Local safety filter in Home

**File modified:**

- `HomeViewModel.kt`

### Problem

Even if the backend filters the rides, the frontend still needs a safety check in case the backend returns unexpected data.

### Solution

Home still applies a local safety filter after receiving rides from the backend. This filter avoids showing past rides, closed rides, cancelled rides, rejected rides, or invalid rides.

### Result

The optimization is safer because the backend reduces the data, but the ViewModel still protects the UI from unexpected results.

---

## 3.3 Avoid duplicated visible loads in Trips

**File modified:**

- `TripViewModel.kt`

### Problem

Trips could be refreshed from different events, such as navigation, reconnection, rating completion, or trip state changes. This could trigger duplicated visible loading operations.

### Solution

A small guard was added to avoid repeated visible loads when a visible load is already running.

### Result

This reduces repeated work in the Trips screen while keeping the important refreshes after real user actions.

---

## 3.4 Hide stale pending rating cards while Trips is loading

**File modified:**

- `TripViewModel.kt`

### Problem

When Trips was refreshing, old pending rating cards could stay visible while the ViewModel was still recalculating the real state.

### Solution

When `loadTrips(showLoading = true)` starts, pending rating cards are temporarily hidden until the new state is loaded.

### Code snippet

```kotlin
uiState = uiState.copy(
    isLoading = true,
    errorMessage = "",
    finishedRideIdForRating = null,
    finishedRiderRideIdForRating = null
)
```

### Result

The screen avoids showing stale UI while Trips is loading. This also makes the refresh behavior cleaner after reconnection or rating completion.

---

## 3.5 Lazy map rendering in TripScreen

**File modified:**

- `TripScreen.kt`

### Problem

The map is one of the most expensive visual components in Trips. Before the optimization, the map could be rendered immediately when entering Mis viajes, increasing memory usage, especially in the **Graphics** category.

### Solution

The map is now rendered on demand. The screen first shows a lightweight section with a **Ver mapa** button. The real map component is mounted only when the user requests it.

### Code snippet

```kotlin
var showMap by rememberSaveable { mutableStateOf(false) }

if (!showMap) {
    Column {
        Text("Ubicación del viaje")
        Text("El mapa se cargará cuando lo necesites.")
        Button(onClick = { showMap = true }) {
            Text("Ver mapa")
        }
    }
    return
}
```

```kotlin
TripLocationCard(
    ...
    mapMarkers = mapMarkersProvider(),
    ...
)
```

### Result

The app avoids loading Mapbox and markers during the initial Trips screen render. This reduces the initial graphics memory usage and makes Trips lighter when the user only wants to check trip details.

---

## 3.6 Avoid unnecessary map marker calculation

**File modified:**

- `TripScreen.kt`

### Problem

Before the lazy map rendering change, map markers could be calculated even when the user did not need to see the map.

### Solution

`viewModel.getMapMarkers()` is now called only when the map is actually rendered.

### Result

This avoids unnecessary marker calculation and supports the lazy map strategy.

---

## 3.7 Remember derived UI values

**Files modified:**

- `TripScreen.kt`
- `RateUserScreen.kt`

### Problem

Some simple UI values were derived repeatedly during recomposition.

### Solution

`remember` was used for safe derived UI values, such as map counters, pending card visibility, rating type checks, and other UI-only values.

### Result

This reduces small repeated calculations during Compose recompositions without moving business logic to the UI.

---

## 3.8 Cleanup of stale rating state

**Files involved:**

- `TripViewModel.kt`
- `RatingViewModel.kt`
- `LocalStorageManager.kt`
- `RatingDraftCache.kt`

### Problem

Pending rating cards or rating drafts could remain in local storage, session state, or memory after they were no longer valid.

### Solution

The rating flow now cleans stale pending state from memory, session, local storage, and cache when the rating is completed or when a new active flow starts.

### Result

The UI avoids duplicated or old rating cards, and offline state restoration is cleaner.

---

## 3.9 Safe cleanup of logs/imports

**Files involved:**

- `RidesService.kt`
- `TripScreen.kt`
- related files touched during the optimization

### Problem

Some logs or unused imports can make the code harder to read and may add unnecessary work during debugging.

### Solution

Only safe cleanup was applied. The implementation avoided aggressive cleanup in sensitive flows such as ratings, offline mode, and local storage because those logs are still useful for debugging.

### Result

The code remains safer and easier to understand without risking important app flows.

---

# 4. Profiling After Micro-Optimizations

## 4.1 Scenario 1 - Rider reserves a ride

### Figure 3.1 - Home after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/21d54f68-39fb-4dd4-97ae-0e11030448de">
    <img src="https://github.com/user-attachments/assets/21d54f68-39fb-4dd4-97ae-0e11030448de" alt="Scenario 1.1 - Home after optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows Home after the backend filtering optimization. The app now requests only upcoming offered rides, so Home has less unnecessary data to process.

---

### Figure 3.2 - Trips navigation after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/11768101-4970-4ab5-84ea-78a4a5a8e3cd">
    <img src="https://github.com/user-attachments/assets/11768101-4970-4ab5-84ea-78a4a5a8e3cd" alt="Scenario 1.2 - Trips navigation after optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the user navigating to Trips and returning to Home. CPU activity remains controlled, and memory stays stable during the navigation.

---

### Figure 3.3 - Reservation and Trips before opening the map

<p align="center">
  <a href="https://github.com/user-attachments/assets/573c15ad-30a6-4d32-96d7-49a72253e36d">
    <img src="https://github.com/user-attachments/assets/573c15ad-30a6-4d32-96d7-49a72253e36d" alt="Scenario 1.3 - Reservation and Trips after optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows Trips after a reservation, before opening the map. Memory is around **260 MB**, and Graphics memory is around **67 MB**. This is lower than the before case, where the same flow reached around **426.3 MB total memory** and **135.3 MB Graphics**.

---

### Figure 3.4 - Keeping Trips open without map rendering

<p align="center">
  <a href="https://github.com/user-attachments/assets/85f384ff-7915-47fb-b270-587455eab310">
    <img src="https://github.com/user-attachments/assets/85f384ff-7915-47fb-b270-587455eab310" alt="Scenario 1.4 - Trips without map rendering" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows Trips while the map is still not rendered. Memory stays stable, showing the benefit of not mounting the map immediately.

---

### Figure 3.5 - Opening the map on demand

<p align="center">
  <a href="https://github.com/user-attachments/assets/cf1d6e59-816a-4a3b-aba2-4d43a7c2a488">
    <img src="https://github.com/user-attachments/assets/cf1d6e59-816a-4a3b-aba2-4d43a7c2a488" alt="Scenario 1.5 - Opening the map on demand" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the expected memory increase after pressing **Ver mapa**. Total memory rises to around **307 MB**, and Graphics memory rises to around **74 MB**. This confirms that the map is now loaded only when the user actually requests it.

---

### Figure 3.6 - Memory decreases after leaving the map flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/43fef3ea-52dd-4506-8b42-75b94469af8b">
    <img src="https://github.com/user-attachments/assets/43fef3ea-52dd-4506-8b42-75b94469af8b" alt="Scenario 1.6 - Memory decreases after leaving map flow" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows that memory decreases after leaving the map/rating flow. Total memory goes down to around **240 MB**, and Graphics memory drops to around **22 MB**, which indicates a cleaner behavior after the heavy visual component is no longer active.

---

## 4.2 Scenario 2 - Driver creates and manages a ride

### Figure 4.1 - Home after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/6588f3fc-57ff-437f-9821-d5d0af14ccc5">
    <img src="https://github.com/user-attachments/assets/6588f3fc-57ff-437f-9821-d5d0af14ccc5" alt="Scenario 2.1 - Home after optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the driver entering Home after optimization. The Home screen benefits from the backend filtering of upcoming offered rides.

---

### Figure 4.2 - Create Ride flow after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/dd0b13ea-7e53-40c7-bcbc-cb32303df987">
    <img src="https://github.com/user-attachments/assets/dd0b13ea-7e53-40c7-bcbc-cb32303df987" alt="Scenario 2.2 - Create Ride after optimization" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the Create Ride flow. CPU activity increases as expected because the app submits a new ride and navigates to Trips.

---

### Figure 4.3 - Trips after creating a driver ride

<p align="center">
  <a href="https://github.com/user-attachments/assets/b7e4a6aa-e5b1-4399-90c0-dc3119526564">
    <img src="https://github.com/user-attachments/assets/b7e4a6aa-e5b1-4399-90c0-dc3119526564" alt="Scenario 2.3 - Trips after creating driver ride" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows Trips after creating a ride as a driver. The screen avoids rendering the map immediately, reducing the initial graphics load. The selected point shows around **251.8 MB total memory** and around **51.7 MB Graphics**.

---

### Figure 4.4 - Opening the map in the driver flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/34fed584-c839-4eed-aeb8-5effa848bdc0">
    <img src="https://github.com/user-attachments/assets/34fed584-c839-4eed-aeb8-5effa848bdc0" alt="Scenario 2.4 - Opening the map in driver flow" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the map being opened on demand in the driver flow. A memory increase is expected because the map component is intentionally mounted. The selected point shows around **384.6 MB total memory** and around **112.5 MB Graphics**.

---

### Figure 4.5 - Leaving the map in the driver flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/6302937f-2015-45ed-83a0-ee2dfcdfbe32">
    <img src="https://github.com/user-attachments/assets/6302937f-2015-45ed-83a0-ee2dfcdfbe32" alt="Scenario 2.5 - Leaving the map in driver flow" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the behavior after leaving the map. Memory decreases again, confirming that the heavy visual section is not always active. The selected point shows around **245.6 MB total memory** and around **36.6 MB Graphics**.

---

### Figure 4.6 - End of driver creation flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/bf21944a-6777-4981-a3b4-813f57ba5c7d">
    <img src="https://github.com/user-attachments/assets/bf21944a-6777-4981-a3b4-813f57ba5c7d" alt="Scenario 2.6 - End of driver creation flow" width="850">
  </a>
</p>

<p align="center"><em>Click on the image to view it in full size.</em></p>

This image shows the end of the driver flow. CPU and memory remain controlled after finishing the creation and management steps.

---

# 5. Before vs After Comparison

## 5.1 Functional and technical comparison

| Area | Before | After | Improvement |
|---|---|---|---|
| Home ride loading | Home could receive more rides and filter locally. | Backend returns only upcoming offered rides. | Less network payload, less JSON parsing, and less local filtering. |
| Trips loading | Trips could execute duplicated visible loads. | A guard avoids repeated visible loads. | Less repeated work during navigation and refresh. |
| Pending rating cards | Old cards could remain visible while loading. | Pending cards are hidden during visible loading. | Cleaner UI and less stale rendering. |
| Map rendering | The map could be mounted immediately in Trips. | The map is rendered only after pressing **Ver mapa**. | Lower initial Graphics memory and lighter Trips screen. |
| Map markers | Markers could be calculated even if the map was not needed. | Markers are calculated only when the map is rendered. | Less unnecessary UI computation. |
| Rating state | Old pending cards/drafts could remain in cache or local storage. | Stale pending state is cleaned after completion or active flows. | Fewer duplicated cards and cleaner offline restoration. |
| Compose recomposition | Some derived values were recalculated. | `remember` is used for safe derived UI values. | Less repeated UI calculation. |

---

## 5.2 Memory comparison

| Flow / Moment | Before | After | Difference |
|---|---:|---:|---:|
| Scenario 1 - Rider opens Trips after reservation | **426.3 MB total** / **135.3 MB Graphics** | **260 MB total** / **67 MB Graphics** before opening map | Around **166 MB less total memory** and **68 MB less Graphics memory** |
| Scenario 1 - Rider opens map on demand | **426.3 MB total** / **135.3 MB Graphics** | **307 MB total** / **74 MB Graphics** after pressing **Ver mapa** | Even with the map opened, memory stayed around **119 MB lower** than before |
| Scenario 1 - After leaving map/rating flow | **426.3 MB total** / **135.3 MB Graphics** | **240 MB total** / **22 MB Graphics** | Around **186 MB less total memory** and a major drop in Graphics memory |
| Scenario 2 - Driver Trips screen before opening map | **385.4 MB total** / **105.6 MB Graphics** | **251.8 MB total** / **51.7 MB Graphics** | Around **133 MB less total memory** and **54 MB less Graphics memory** |
| Scenario 2 - Driver opens map on demand | **385.4 MB total** / **105.6 MB Graphics** | **384.6 MB total** / **112.5 MB Graphics** | Similar memory cost, but now it only happens when the user explicitly opens the map |
| Scenario 2 - Driver leaves map | **385.4 MB total** / **105.6 MB Graphics** | **245.6 MB total** / **36.6 MB Graphics** | Around **140 MB less total memory** and **69 MB less Graphics memory** |

---

## 5.3 Summary of memory improvement

The biggest improvement appears in the Trips screen before opening the map. In Scenario 1, the initial Trips memory after reservation decreased from around **426.3 MB** to around **260 MB**. In Scenario 2, the driver Trips screen decreased from around **385.4 MB** to around **251.8 MB** before opening the map.

The map still produces a memory increase when it is opened, which is expected. However, the important change is that this cost is no longer paid during the initial Trips screen load. The app now loads the map only when the user asks for it.

---

# 6. Main Findings

## Finding 1 - Trips was the most expensive screen

The highest memory usage appeared when opening Trips after reservations or driver actions. This makes sense because Trips loads active rides, reservations, ratings, local storage, cache, and location/map data.

---

## Finding 2 - The map had a clear impact on Graphics memory

Before the optimization, the reservation flow reached around **426.3 MB total memory** and **135.3 MB Graphics**. After lazy map rendering, the Trips screen before opening the map stayed around **260 MB total memory** and **67 MB Graphics**.

This shows that avoiding immediate map rendering reduced the initial cost of opening Trips.

---

## Finding 3 - Opening the map still increases memory, but now it is intentional

After pressing **Ver mapa**, memory increased because the map was loaded. This is expected behavior. The important improvement is that this cost now happens only when the user actually needs the map.

---

## Finding 4 - Memory behavior is cleaner after leaving the heavy flow

After leaving the map/rating flow, memory decreased again. This suggests that the app no longer keeps the heavy map component active all the time.

---

## Finding 5 - Backend filtering reduced unnecessary Home processing

The Home optimization moved the first filtering step to the backend. Instead of loading a broader ride list and filtering everything locally, the app now requests only upcoming offered rides. This reduces the amount of data processed before rendering Home.

---

# 7. Conclusion

The profiling process showed that the most expensive moments were related to Home ride loading, Trips screen loading, and map rendering. Based on those findings, we implemented small and safe micro-optimizations focused on reducing unnecessary work.

The most important improvements were:

- backend filtering for upcoming offered rides;
- local safety filtering in Home;
- avoiding duplicated visible loads in Trips;
- hiding stale pending rating cards while loading;
- lazy map rendering in TripScreen;
- avoiding unnecessary marker calculation;
- using `remember` for safe derived UI values;
- cleaning stale rating state.

Overall, the app keeps the same functionality and user flow, but Home now receives fewer unnecessary rides from the backend and Trips is lighter during its initial load. The map is still available, but it is loaded only when the user requests it. This improves the initial performance of the Trips screen and reduces unnecessary graphics memory usage.

These optimizations are small, safe, and consistent with the app architecture.