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
### 📱 Android Studio Profiler Setup

The Kotlin application was profiled using **Android Studio Profiler - View Live Telemetry** on a real Android device. The objective was to identify expensive moments in the app, apply small and safe micro-optimizations, and compare the app behavior before and after the changes.

The profiling focused on two main user flows:

| Scenario | Flow | Purpose |
|---|---|---|
| **Scenario 1** | Rider reserves a ride | Analyze Home, reservation creation, Trips loading, and rider map behavior. |
| **Scenario 2** | Driver creates and manages a ride | Analyze Create Ride, active driver trip, reservation management, map rendering, and rating flow. |

---

### 🔎 Profiling Before Micro-Optimizations

Before implementing the optimizations, the app already worked correctly, but the profiler showed that some screens were more expensive than others. The highest memory usage appeared mainly when entering **Trips**, especially when the map and trip state were loaded at the same time.

#### 🧍 Scenario 1 - Rider reserves a ride

The rider flow starts from Home, then the user opens Trips, returns to Home, reserves a ride, and enters Trips again to check the reservation.

##### Home baseline

<p align="center">
  <a href="https://github.com/user-attachments/assets/db3f965b-9397-44b7-9d80-753979fdfbef" target="_blank">
    <img 
      alt="Scenario 1.1 - Home baseline before optimization"
      src="https://github.com/user-attachments/assets/db3f965b-9397-44b7-9d80-753979fdfbef"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Home was used as the baseline for the rider flow. CPU usage was moderate and memory remained stable before starting the reservation process.

##### Opening Trips before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/9764d669-4015-4169-b934-7b1a7f88b199" target="_blank">
    <img 
      alt="Scenario 1.2 - Opening Trips before optimization"
      src="https://github.com/user-attachments/assets/9764d669-4015-4169-b934-7b1a7f88b199"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

When entering Trips, the app loaded trip state, reservations, local data, and UI components. This produced a visible CPU increase.

##### Reservation and Trips before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/030d87b9-ef1c-4f9e-8f2b-cf70467311a7" target="_blank">
    <img 
      alt="Scenario 1.3 - Reservation and Trips before optimization"
      src="https://github.com/user-attachments/assets/030d87b9-ef1c-4f9e-8f2b-cf70467311a7"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

After making a reservation and entering Trips, memory increased significantly. The selected point showed around **426.3 MB total memory** and **135.3 MB Graphics**. This suggested that the screen was mounting expensive visual components too early, especially the map.

---

#### 🚗 Scenario 2 - Driver creates and manages a ride

The driver flow includes Home, Create Ride, Trips, reservation management, starting and finishing the ride, and the rating flow.

##### Home baseline

<p align="center">
  <a href="https://github.com/user-attachments/assets/92e4eee9-3381-434e-8193-8eee51173230" target="_blank">
    <img 
      alt="Scenario 2.1 - Home baseline before optimization"
      src="https://github.com/user-attachments/assets/92e4eee9-3381-434e-8193-8eee51173230"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

This was the starting point of the driver flow, before creating and managing a ride.

##### Create Ride before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/53e580a6-733b-497a-b91a-873ac581c726" target="_blank">
    <img 
      alt="Scenario 2.2 - Create Ride before optimization"
      src="https://github.com/user-attachments/assets/53e580a6-733b-497a-b91a-873ac581c726"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

The Create Ride screen showed expected CPU and memory activity because the app loaded the form and prepared the ride creation flow.

##### Driver trip management before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/26759ee9-f14a-4981-97ce-59e1357a0919" target="_blank">
    <img 
      alt="Scenario 2.3 - Driver trip management before optimization"
      src="https://github.com/user-attachments/assets/26759ee9-f14a-4981-97ce-59e1357a0919"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Trips was one of the most expensive moments in the driver flow because it loaded active trip data, reservations, location information, and map-related UI. The selected point showed around **385.4 MB total memory** and **105.6 MB Graphics**.

##### Finish ride and rating before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/aa72e06e-2f6c-440e-b88a-ea85fc022ce8" target="_blank">
    <img 
      alt="Scenario 2.4 - Finish ride and rating before optimization"
      src="https://github.com/user-attachments/assets/aa72e06e-2f6c-440e-b88a-ea85fc022ce8"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

After finishing the ride, the app updated trip state, rating state, local storage, and the UI. This generated expected CPU activity.

##### Rating card cleanup before optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/add08b5d-119a-45b9-ac90-6f259869faa7" target="_blank">
    <img 
      alt="Scenario 2.5 - Rating card cleanup before optimization"
      src="https://github.com/user-attachments/assets/add08b5d-119a-45b9-ac90-6f259869faa7"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Memory decreased after finishing the rating/card flow, but Trips had already paid the cost of loading heavy visual components earlier.

---

### 🛠️ Implemented Micro-Optimizations

The optimizations were intentionally small and focused on reducing unnecessary work without changing the user flow or the main architecture.

#### 🏠 Backend Filtering for Upcoming Offered Rides

Before this change, Home could receive more rides than necessary and then filter them locally. This increased network payload, JSON parsing, local filtering, and UI processing.

The backend query was adjusted so Home requests only relevant rides:

- `state == OFERTADO`
- `date > today`
- or `date == today && departure_time >= current time`

| Relevant Component | Purpose |
|---|---|
| `RidesApi` | Defines the optimized Supabase query. |
| `RidesService` | Builds the date/time filter using the current device date and time. |
| `RidesRepository` | Exposes the optimized method to the ViewModel layer. |
| `HomeViewModel` | Uses the optimized ride loading method and keeps a local safety filter. |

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

This reduces unnecessary data before the app starts rendering the Home ride list.

---

#### 🧹 Local Safety Filtering in Home

Even though the backend now returns fewer rides, Home still applies a local safety filter. This prevents unexpected data from being displayed if the backend returns a past, cancelled, rejected, or finished ride.

| Relevant Component | Purpose |
|---|---|
| `HomeViewModel` | Keeps a defensive filter before rendering rides. |
| `isRelevantHomeRide()` | Validates state and date/time before showing a ride. |

This keeps the optimization safe while preserving the expected business behavior.

---

#### 🔁 Avoiding Duplicated Visible Loads in Trips

Trips can be refreshed from navigation, reconnection, rating completion, or trip state changes. To avoid repeated visible loads, a small loading guard was added.

| Relevant Component | Purpose |
|---|---|
| `TripViewModel` | Controls Trips loading and refresh behavior. |
| `isLoadingTripsJobActive` | Avoids duplicated visible loading operations. |

This reduces repeated work without blocking important silent refreshes after real user actions.

---

#### ⭐ Hiding Stale Pending Rating Cards During Loading

When Trips was refreshing, old pending rating cards could remain visible while the ViewModel recalculated the real state.

```kotlin
uiState = uiState.copy(
    isLoading = true,
    errorMessage = "",
    finishedRideIdForRating = null,
    finishedRiderRideIdForRating = null
)
```

| Relevant Component | Purpose |
|---|---|
| `TripViewModel` | Temporarily hides pending rating cards during visible loading. |
| `TripScreen` | Displays the recalculated state after loading finishes. |

This avoids stale UI and makes the refresh behavior cleaner after reconnection or rating completion.

---

#### 🗺️ Lazy Map Rendering in Trips

<p align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <a href="https://github.com/user-attachments/assets/93b5f89b-2aa0-4de5-8207-7b9f8048aa42" target="_blank">
          <img 
            src="https://github.com/user-attachments/assets/93b5f89b-2aa0-4de5-8207-7b9f8048aa42"
            alt="First profiling image"
            width="280"
          />
        </a>
      </td>
      <td align="center" width="50%">
        <a href="https://github.com/user-attachments/assets/f7ef1b18-ff78-4251-8137-c49ef61994c2" target="_blank">
          <img 
            src="https://github.com/user-attachments/assets/f7ef1b18-ff78-4251-8137-c49ef61994c2"
            alt="Second profiling image"
            width="280"
          />
        </a>
      </td>
    </tr>
  </table>
</p>

<p align="center"><em>Click on each image to view it in full size.</em></p>


The map was the most important visual micro-optimization. Before this change, Trips could mount the map immediately when entering the screen. After the change, the screen first displays a lightweight section and only mounts the map when the user presses **Ver mapa**.

| Relevant Component | Purpose |
|---|---|
| `TripScreen` | Controls the local UI state for showing or hiding the map. |
| `TripLocationSection` | Shows the lightweight placeholder first. |
| `TripLocationCard` | Mounts Mapbox only when the user opens the map. |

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

This avoids loading Mapbox and markers during the initial Trips render, reducing initial Graphics memory usage.

---

#### 📍 Avoiding Unnecessary Map Marker Calculation

Before the lazy map rendering change, map markers could be calculated even when the user did not need to see the map.

Now, `viewModel.getMapMarkers()` is only called when the map is actually rendered.

| Relevant Component | Purpose |
|---|---|
| `TripScreen` | Delays calling `mapMarkersProvider()`. |
| `TripViewModel` | Still provides marker data when the map needs it. |

This supports the lazy map strategy and avoids unnecessary UI computation.

---

#### 🧠 Remembering Derived UI Values

Some simple UI values were derived repeatedly during recomposition. `remember` was used only for safe UI-derived values, such as map counters, pending card visibility, and rating type checks.

| Relevant Component | Purpose |
|---|---|
| `TripScreen` | Reduces repeated UI calculations in Trips. |
| `RateUserScreen` | Reduces repeated rating type and UI-derived checks. |

This does not move business logic to the UI. It only avoids small repeated calculations during recompositions.

---

#### 🧼 Safe Cleanup of Logs, Imports, and Stale State

Only safe cleanup was applied. Aggressive cleanup was avoided in sensitive flows such as ratings, offline behavior, local storage, and payments.

| Cleanup Area | Result |
|---|---|
| Logs | Some diagnostic logs were protected or reduced when safe. |
| Imports | Unused imports were cleaned in touched files. |
| Rating state | Old pending rating states and drafts are cleaned when they are no longer valid. |
| Payments | Not modified to avoid affecting a teammate's work. |

This improved readability without risking important app flows.

---

### 📊 Profiling After Micro-Optimizations

After the optimizations, the app kept the same functionality, but the expensive parts were loaded more carefully. The most visible improvement appeared in Trips before opening the map.

#### 🧍 Scenario 1 - Rider reserves a ride

##### Home after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/21d54f68-39fb-4dd4-97ae-0e11030448de" target="_blank">
    <img 
      alt="Scenario 1.1 - Home after optimization"
      src="https://github.com/user-attachments/assets/21d54f68-39fb-4dd4-97ae-0e11030448de"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Home now requests only upcoming offered rides from the backend, reducing unnecessary data before rendering the feed.

##### Trips navigation after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/11768101-4970-4ab5-84ea-78a4a5a8e3cd" target="_blank">
    <img 
      alt="Scenario 1.2 - Trips navigation after optimization"
      src="https://github.com/user-attachments/assets/11768101-4970-4ab5-84ea-78a4a5a8e3cd"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Navigation between Home and Trips remained stable after the changes.

##### Reservation and Trips before opening the map

<p align="center">
  <a href="https://github.com/user-attachments/assets/573c15ad-30a6-4d32-96d7-49a72253e36d" target="_blank">
    <img 
      alt="Scenario 1.3 - Reservation and Trips after optimization"
      src="https://github.com/user-attachments/assets/573c15ad-30a6-4d32-96d7-49a72253e36d"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Trips now loads without mounting the map immediately. Memory stayed around **260 MB total** and **67 MB Graphics**, which is much lower than the previous **426.3 MB total** and **135.3 MB Graphics**.

##### Trips kept open without map rendering

<p align="center">
  <a href="https://github.com/user-attachments/assets/85f384ff-7915-47fb-b270-587455eab310" target="_blank">
    <img 
      alt="Scenario 1.4 - Trips without map rendering"
      src="https://github.com/user-attachments/assets/85f384ff-7915-47fb-b270-587455eab310"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Keeping Trips open without opening the map kept memory stable.

##### Opening the map on demand

<p align="center">
  <a href="https://github.com/user-attachments/assets/cf1d6e59-816a-4a3b-aba2-4d43a7c2a488" target="_blank">
    <img 
      alt="Scenario 1.5 - Opening the map on demand"
      src="https://github.com/user-attachments/assets/cf1d6e59-816a-4a3b-aba2-4d43a7c2a488"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

When the user presses **Ver mapa**, memory increases as expected because Mapbox is mounted intentionally. The selected point showed around **307 MB total** and **74 MB Graphics**.

##### Leaving the map flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/43fef3ea-52dd-4506-8b42-75b94469af8b" target="_blank">
    <img 
      alt="Scenario 1.6 - Memory decreases after leaving map flow"
      src="https://github.com/user-attachments/assets/43fef3ea-52dd-4506-8b42-75b94469af8b"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

After leaving the map/rating flow, memory went down to around **240 MB total** and **22 MB Graphics**.

---

#### 🚗 Scenario 2 - Driver creates and manages a ride

##### Home after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/6588f3fc-57ff-437f-9821-d5d0af14ccc5" target="_blank">
    <img 
      alt="Scenario 2.1 - Home after optimization"
      src="https://github.com/user-attachments/assets/6588f3fc-57ff-437f-9821-d5d0af14ccc5"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

The driver flow also benefits from the optimized Home backend query.

##### Create Ride after optimization

<p align="center">
  <a href="https://github.com/user-attachments/assets/dd0b13ea-7e53-40c7-bcbc-cb32303df987" target="_blank">
    <img 
      alt="Scenario 2.2 - Create Ride after optimization"
      src="https://github.com/user-attachments/assets/dd0b13ea-7e53-40c7-bcbc-cb32303df987"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Create Ride produced expected CPU activity because the app submits the ride and navigates to Trips.

##### Trips after creating a driver ride

<p align="center">
  <a href="https://github.com/user-attachments/assets/b7e4a6aa-e5b1-4399-90c0-dc3119526564" target="_blank">
    <img 
      alt="Scenario 2.3 - Trips after creating driver ride"
      src="https://github.com/user-attachments/assets/b7e4a6aa-e5b1-4399-90c0-dc3119526564"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Trips now avoids rendering the map immediately. The selected point showed around **251.8 MB total memory** and **51.7 MB Graphics**, compared with the previous **385.4 MB total** and **105.6 MB Graphics**.

##### Opening the map in the driver flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/34fed584-c839-4eed-aeb8-5effa848bdc0" target="_blank">
    <img 
      alt="Scenario 2.4 - Opening the map in driver flow"
      src="https://github.com/user-attachments/assets/34fed584-c839-4eed-aeb8-5effa848bdc0"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

Opening the map still increases memory, but now this cost only happens when the driver explicitly requests it. The selected point showed around **384.6 MB total memory** and **112.5 MB Graphics**.

##### Leaving the map in the driver flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/6302937f-2015-45ed-83a0-ee2dfcdfbe32" target="_blank">
    <img 
      alt="Scenario 2.5 - Leaving the map in driver flow"
      src="https://github.com/user-attachments/assets/6302937f-2015-45ed-83a0-ee2dfcdfbe32"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

After leaving the map, memory decreased again. The selected point showed around **245.6 MB total memory** and **36.6 MB Graphics**.

##### End of driver creation flow

<p align="center">
  <a href="https://github.com/user-attachments/assets/bf21944a-6777-4981-a3b4-813f57ba5c7d" target="_blank">
    <img 
      alt="Scenario 2.6 - End of driver creation flow"
      src="https://github.com/user-attachments/assets/bf21944a-6777-4981-a3b4-813f57ba5c7d"
      style="max-width: 100%; height: auto;"
      width="850"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

At the end of the driver flow, CPU and memory remained controlled after finishing the main interactions.

---

### 📈 Before vs After Comparison

#### Functional and technical comparison

| Area | Before | After | Improvement |
|---|---|---|---|
| Home ride loading | Home could receive more rides and filter locally. | Backend returns only upcoming offered rides. | Less network payload, JSON parsing, and local filtering. |
| Trips loading | Trips could execute duplicated visible loads. | A guard avoids repeated visible loads. | Less repeated work during navigation and refresh. |
| Pending rating cards | Old cards could remain visible while loading. | Pending cards are hidden during visible loading. | Cleaner UI and less stale rendering. |
| Map rendering | The map could be mounted immediately in Trips. | The map is rendered only after pressing **Ver mapa**. | Lower initial Graphics memory. |
| Map markers | Markers could be calculated even if the map was not needed. | Markers are calculated only when the map is rendered. | Less unnecessary UI computation. |
| Rating state | Old pending cards or drafts could remain in cache/local storage. | Stale pending state is cleaned after completion or active flows. | Fewer duplicated cards and cleaner offline restoration. |
| Compose recomposition | Some derived values were recalculated. | `remember` is used for safe derived UI values. | Less repeated UI calculation. |

#### Memory comparison

| Flow / Moment | Before | After | Difference |
|---|---:|---:|---:|
| Scenario 1 - Rider opens Trips after reservation | **426.3 MB total** / **135.3 MB Graphics** | **260 MB total** / **67 MB Graphics** before opening map | Around **166 MB less total memory** and **68 MB less Graphics memory** |
| Scenario 1 - Rider opens map on demand | **426.3 MB total** / **135.3 MB Graphics** | **307 MB total** / **74 MB Graphics** after pressing **Ver mapa** | Even with the map opened, total memory stayed around **119 MB lower** than before |
| Scenario 1 - After leaving map/rating flow | **426.3 MB total** / **135.3 MB Graphics** | **240 MB total** / **22 MB Graphics** | Around **186 MB less total memory** and a major Graphics memory drop |
| Scenario 2 - Driver Trips before opening map | **385.4 MB total** / **105.6 MB Graphics** | **251.8 MB total** / **51.7 MB Graphics** | Around **133 MB less total memory** and **54 MB less Graphics memory** |
| Scenario 2 - Driver opens map on demand | **385.4 MB total** / **105.6 MB Graphics** | **384.6 MB total** / **112.5 MB Graphics** | Similar memory cost, but now it only happens when the map is explicitly opened |
| Scenario 2 - Driver leaves map | **385.4 MB total** / **105.6 MB Graphics** | **245.6 MB total** / **36.6 MB Graphics** | Around **140 MB less total memory** and **69 MB less Graphics memory** |

---

###  Main Findings

The profiling process showed that **Trips was the most expensive screen**, mainly because it combines active trips, reservations, local state, rating state, location data, and map rendering.

The most visible improvement came from **lazy map rendering**. Before the optimization, Trips could load the map immediately. After the optimization, the map is loaded only when the user presses **Ver mapa**. This reduced the initial memory cost of opening Trips.

The map still increases memory when opened, which is expected. However, the cost is now intentional and user-driven instead of happening automatically during the initial screen load.

Backend filtering also improved Home because the app now receives fewer unnecessary rides from Supabase before rendering the feed.

---

###  Kotlin Micro-Optimization Conclusion

The implemented micro-optimizations kept the same user flow and functionality while reducing unnecessary work in key screens.

The main improvements were:

- backend filtering for upcoming offered rides;
- local safety filtering in Home;
- duplicated visible load prevention in Trips;
- pending rating cleanup during loading;
- lazy map rendering in Trips;
- delayed map marker calculation;
- safe use of `remember` for derived UI values;
- cleanup of stale rating state.

Overall, Home now processes fewer unnecessary rides, and Trips is lighter during its initial load. The most important performance improvement was observed in memory usage before opening the map, especially in the Graphics category.

## 🧩 Flutter

This section documents the micro-optimization work implemented in the Flutter version of the app. The objective was to evaluate the app with Flutter DevTools before the optimizations, identify unnecessary processing or rendering work, implement code-level improvements, and then profile the app again to validate the impact of the changes.

The analysis focused mainly on:

| Area Evaluated | Reason |
|---|---|
| **Login and initial ride offer loading** | This flow loads a large amount of app information after authentication and may trigger several backend requests at the same time. |
| **Ride offer and reservation flow** | These screens depend on backend data and can be affected by repeated or non-centralized endpoint calls. |
| **Active ride screen with GPS tracking** | GPS updates can generate repeated location reads, distance calculations, map refreshes, and UI rendering work. |
| **Ride lifecycle flow** | The full ride process includes reservation, acceptance, ride start, active tracking, finish, payment, and rating, making it a representative real-use scenario. |

---

### 🧪 Profiling Methodology

Before implementing the micro-optimizations, the app was executed and evaluated using **Flutter DevTools**. The test was performed on a real usage flow instead of isolated screens, because the objective was to observe how the app behaved during a realistic ride experience.

The profiling tools used were:

| Tool | Purpose |
|---|---|
| **Performance View** | Used to analyze Flutter frames, UI thread activity, raster activity, and jank frames. |
| **CPU Profiler / CPU Flame Chart** | Used to identify expensive operations, asynchronous callbacks, timers, GPS-related activity, rendering work, and repeated execution paths. |
| **Network behavior observation** | Used to identify repeated endpoint usage and opportunities to centralize backend access logic. |

The app flow was recorded while performing the following actions:

1. Open the application.
2. Log into the platform.
3. Load and review the available ride offers.
4. Create a ride offer.
5. Reserve an available ride.
6. Accept the reservation as a driver.
7. Start the ride.
8. Stay for a longer period in the active ride screen to observe GPS behavior.
9. Finish the ride.
10. Complete the payment process.
11. Rate the trip after completion.

This flow was selected because it activates the most important user-facing and technical features of the app: authentication, backend fetching, ride offer loading, reservation management, GPS tracking, ride state updates, payment confirmation, and rating submission.

---

### 📹 Before Optimization Evidence

<img width="1600" height="479" alt="WhatsApp Image 2026-05-23 at 3 59 22 AM" src="https://github.com/user-attachments/assets/3c3ed7f1-9fdb-48b8-b719-bd83a6ed8f7e" />
<img width="1600" height="256" alt="WhatsApp Image 2026-05-23 at 4 00 44 AM" src="https://github.com/user-attachments/assets/5a399814-f3de-4611-8a80-4913bd6d582d" />

---

## 🔎 Initial Profiling Insights

#### 1. CPU Flame Chart Evidence

The CPU Flame Chart showed activity related to location processing, asynchronous callbacks, timers, MethodChannel communication, and Flutter frame rendering.

Relevant observed patterns included:

| Evidence in Flame Chart | Interpretation |
|---|---|
| **Geolocator / location-related calls** | The app was actively receiving and processing GPS updates. |
| **MethodChannel activity** | Flutter was communicating with native Android services for location-related operations. |
| **Timers and asynchronous callbacks** | The active ride flow included repeated asynchronous processing. |
| **drawFrame and rendering pipeline calls** | Location and state updates were connected with UI rendering work. |

This suggested that the GPS-based feature was a valid candidate for micro-optimization, because location updates could trigger repeated distance calculations, map updates, and UI refreshes.

#### 2. Flutter Frames Evidence

The Flutter frames analysis showed several jank frames during the recorded flow. Some frames exceeded the expected frame budget for maintaining smooth 60 FPS performance.

This means that, at specific moments, the app required more time than expected to process or render frames. These moments were mainly associated with:

| Moment | Possible Cause |
|---|---|
| **Initial loading after login** | Large data loading and repeated backend-related operations. |
| **Ride offer loading** | Backend calls and UI rendering happening close together. |
| **Active ride with GPS tracking** | Frequent location updates, map updates, and UI refreshes. |

This evidence supported the decision to optimize both the data-fetching layer and the GPS/map behavior.

---

## ⚙️ Implemented Micro-Optimizations

### 1. 🗺️ Early Stop of Map Tracking and Location Sharing

#### Problem

Originally, the ride map flow could remain active until the trip was formally finished. This meant that the app could continue:

- requesting the rider’s location,
- publishing location updates,
- refreshing map information,
- rendering map-related UI,
- consuming CPU, battery, and network resources.

This was unnecessary once the rider had already been picked up or when all passengers had already been collected.

#### Before Optimization

The previous behavior can be represented as follows:

```dart
Future<void> loadRiderRideMap({
  required String rideId,
  required int? riderUserId,
  required int driverUserId,
  required String driverName,
}) async {
  final currentLocation = await locationService.getCurrentLocation();

  if (riderUserId != null) {
    await _publishUserLocationIfMoved(
      rideId: rideId,
      userId: riderUserId,
      latitude: currentLocation.latitude,
      longitude: currentLocation.longitude,
    );
  }

  final result = await getRideMapLocations(
    rideId: rideId,
    passengerNamesByUserId: {driverUserId: driverName},
    originLatitude: currentLocation.latitude,
    originLongitude: currentLocation.longitude,
  );

  // Map flow remained active until ride completion.
}
```

In this model, location sharing and map updates could continue even after they stopped adding value to the user experience.

#### Optimization Implemented

We added logic to stop the map flow as soon as location tracking is no longer useful.

##### Rider-side optimization

```dart
if (riderUserId != null) {
  final canShareLocation = await _canCurrentUserShareLocation(
    rideId: rideId,
    userId: riderUserId,
  );

  if (!canShareLocation) {
    stopRealtimeUpdates();
    _emitIfOpen(
      state.copyWith(
        status: RideMapStatus.empty,
        locations: const [],
        driverLatitude: null,
        driverLongitude: null,
        message: 'Ya fuiste recogido. El mapa se detuvo.',
        isOffline: false,
        isPermissionBlocked: false,
      ),
    );
    return;
  }
}
```

##### Driver-side optimization

```dart
if (nextLocations.isEmpty) {
  stopRealtimeUpdates();
  _emitIfOpen(
    state.copyWith(
      status: RideMapStatus.empty,
      locations: const [],
      message:
          'Todos los pasajeros fueron recogidos. El mapa se detuvo.',
      clearMessage: false,
      isOffline: false,
    ),
  );
  return;
}
```

#### Why This Is a Micro-Optimization

This optimization does not change the main business logic of the ride. Instead, it reduces unnecessary technical work once the map is no longer needed.

| Improvement | Impact |
|---|---|
| **Fewer GPS reads** | Reduces device sensor usage. |
| **Fewer location publishes** | Reduces network activity. |
| **Fewer map updates** | Reduces rendering and UI work. |
| **Less background processing** | Improves CPU and battery behavior. |
| **Clearer user state** | Users receive a message when map tracking stops. |

---

### 2. 🔗 Centralization of Endpoints and Remote Access Logic

#### Problem

Before this optimization, endpoint usage and request logic were more repetitive and distributed across different remote data sources. This produced:

- duplicated request-building logic,
- repeated hardcoded endpoint strings,
- higher maintenance cost,
- higher risk of inconsistencies,
- repeated logic in backend access paths.

Although this was not the heaviest rendering problem, it created unnecessary complexity in repeated data operations.

#### Before Optimization

A representative version of the previous logic would look like this:

```dart
final userResponse = await dio.get(
  '/rest/v1/users',
  queryParameters: {'auth_id': 'eq.${auth.authId}', 'select': '*'},
);

final riderResponse = await dio.get(
  '/rest/v1/riders',
  queryParameters: {'user_id': 'eq.$userId'},
);

final driverResponse = await dio.get(
  '/rest/v1/drivers',
  queryParameters: {'user_id': 'eq.$userId'},
);
```

This pattern repeated endpoint strings and query-building logic in different parts of the data layer.

#### Optimization Implemented

We centralized endpoints in a single constants file:

```dart
class ApiConstants {
  static const String users = '/rest/v1/users';
  static const String riders = '/rest/v1/riders';
  static const String drivers = '/rest/v1/drivers';
  static const String rides = '/rest/v1/rides';
  static const String vehicles = '/rest/v1/vehicles';
  static const String zones = '/rest/v1/zones';
  static const String userSharedLocations = '/rest/v1/user_shared_locations';

  static String rpc(String functionName) => '/rest/v1/rpc/$functionName';
}
```

We also encapsulated repeated profile-loading logic:

```dart
final rider = await _loadProfile(
  endpoint: ApiConstants.riders,
  userId: userId,
);

final driver = await _loadProfile(
  endpoint: ApiConstants.drivers,
  userId: userId,
);
```

Helper method:

```dart
Future<ProfileModel?> _loadProfile({
  required String endpoint,
  required int userId,
}) async {
  final response = await dio.get(
    endpoint,
    queryParameters: {'user_id': 'eq.$userId'},
  );

  final data = response.data as List<dynamic>;
  if (data.isEmpty) {
    return null;
  }

  return ProfileModel.fromJson(data.first as Map<String, dynamic>);
}
```

Another centralized endpoint example:

```dart
final response = await dio.get(
  ApiConstants.userSharedLocations,
  queryParameters: {
    'select':
        'id,user_id,ride_id,latitude,longitude,timestamp,is_sharing_enabled',
    'ride_id': 'eq.$rideId',
    'user_id': 'in.(${userIds.join(',')})',
    'is_sharing_enabled': 'eq.true',
    'order': 'timestamp.desc',
  },
);
```

#### Why This Is a Micro-Optimization

This optimization improves the data layer by reducing duplicated work and making remote access more consistent.

| Improvement | Impact |
|---|---|
| **Centralized endpoint definitions** | Reduces repeated hardcoded strings. |
| **Reusable helper methods** | Avoids duplicated request logic. |
| **Consistent request structure** | Reduces the risk of mismatched queries. |
| **Simpler maintenance** | Makes future endpoint changes safer and faster. |
| **Cleaner repeated execution paths** | Improves readability and reduces unnecessary logic duplication. |

---

### 3. 📡 Replacing Periodic Polling with Event-Driven Realtime Updates

#### Problem

Before this optimization, a typical way to keep ride screens updated was to poll every few seconds. This means the app could repeatedly ask the backend for updates even when nothing had changed.

That strategy can produce:

- unnecessary network requests,
- repeated rebuilds,
- CPU usage during stable periods,
- battery consumption,
- unnecessary timeline activity.

#### Before Optimization

A representative polling-based approach would look like this:

```dart
Timer.periodic(const Duration(seconds: 5), (_) async {
  await loadActiveRide(riderId: riderId);
});
```

or:

```dart
Timer.periodic(const Duration(seconds: 5), (_) async {
  await loadActiveRide(driverId: driverId);
});
```

This means the screen refreshes repeatedly, even if the ride state remains unchanged.

#### Optimization Implemented

We replaced periodic polling with event-driven realtime updates. Now the app subscribes to relevant ride or reservation changes and reloads only when something actually changes.

##### Driver-side realtime subscription

```dart
void _syncRealtimeSubscription(String rideId) {
  if (_subscribedRideId == rideId) {
    return;
  }

  _clearRealtimeSubscription();
  _subscribedRideId = rideId;
  _activeRideSubscription = realtimeService.watchDriverRide(
    rideId: rideId,
    onChange: _handleRealtimeChange,
  );
}

void _handleRealtimeChange() {
  if (_isRealtimeReloadRunning || isClosed) {
    return;
  }

  _isRealtimeReloadRunning = true;
  reloadActiveRide().whenComplete(() {
    _isRealtimeReloadRunning = false;
  });
}
```

##### Rider-side realtime subscription

```dart
void _syncRealtimeSubscription({
  required String rideId,
  required String reservationId,
}) {
  final key = '$rideId|$reservationId';
  if (_subscribedRideKey == key) {
    return;
  }

  _clearRealtimeSubscription();
  _subscribedRideKey = key;
  _activeRideSubscription = realtimeService.watchRiderRide(
    rideId: rideId,
    reservationId: reservationId,
    onChange: _handleRealtimeChange,
  );
}

void _handleRealtimeChange() {
  if (_isRealtimeReloadRunning || isClosed) {
    return;
  }

  _isRealtimeReloadRunning = true;
  reloadActiveRide().whenComplete(() {
    _isRealtimeReloadRunning = false;
  });
}
```

#### Why This Is a Micro-Optimization

This optimization reduces background work by updating the app only when relevant data changes.

| Improvement | Impact |
|---|---|
| **No blind polling** | Avoids refresh cycles when nothing changed. |
| **Fewer redundant network calls** | Reduces backend and network usage. |
| **Fewer repeated UI rebuilds** | Improves UI stability. |
| **Lower CPU activity during idle states** | Reduces unnecessary background work. |
| **Faster reaction to real changes** | Updates happen when relevant events occur. |

---

## 📊 After Optimization Profiling

After implementing the micro-optimizations, the same user flow was tested again using Flutter DevTools.

The second profiling session followed the same sequence used in the initial test:

1. Open the app.
2. Log in.
3. Load ride offers.
4. Create a ride offer.
5. Reserve a ride.
6. Accept the reservation.
7. Start the ride.
8. Stay in the active ride screen to observe GPS behavior.
9. Finish the ride.
10. Complete payment.
11. Rate the trip.

---

### ✅ Results After Optimization

#### 1. Reduced GPS and map execution over time

After the optimization, map tracking and location sharing stopped earlier when the rider had already been picked up or when all passengers had been collected.

This reduced unnecessary processing over time because the app no longer continued location sharing and map updates until the formal end of the ride.

| Before Optimization | After Optimization |
|---|---|
| Location sharing could continue until the ride ended. | Location sharing stops when it is no longer useful. |
| Map updates could continue after pickup. | Map flow stops after pickup or after all passengers are collected. |
| GPS and map work continued longer. | GPS and map work is reduced during the remaining ride time. |

#### 2. Cleaner CPU Flame Chart behavior

The new CPU profiling evidence shows less prolonged GPS-related execution over time. The Flame Chart still contains normal rendering and asynchronous work, but the location/map-related flow is reduced because tracking stops earlier.

This supports the idea that the optimization reduced the execution time of unnecessary GPS and map work during the ride lifecycle.

#### 3. Fewer visible jank moments in Flutter frames

The new Performance View shows fewer slow-frame moments during the tested flow. While some frame activity is still expected because the app continues rendering screens and processing events, the amount of visible jank is reduced compared with the previous profiling session.

This suggests that the optimized version reduced part of the unnecessary UI and processing load, especially in the map and ride tracking flow.

---

### 📷 After Optimization Evidence
<img width="1600" height="792" alt="WhatsApp Image 2026-05-23 at 4 16 00 AM" src="https://github.com/user-attachments/assets/85804acc-df17-4a72-8f36-9414a78be7e9" />
<img width="1600" height="219" alt="WhatsApp Image 2026-05-23 at 4 16 21 AM" src="https://github.com/user-attachments/assets/9420d409-4f8d-41de-b9b6-f32e25b7b3a5" />


---

## 📌 Before vs After Summary

| Area | Before Optimization | After Optimization | Impact |
|---|---|---|---|
| **GPS and map tracking** | Continued until the ride was formally finished. | Stops when the rider is picked up or all passengers are collected. | Reduces GPS, network, CPU, and rendering work. |
| **Endpoint usage** | Endpoints and request logic were repeated across different files. | Endpoints and common request logic are centralized. | Improves consistency and reduces duplicated logic. |
| **Ride state updates** | Could rely on repeated polling or repeated reload patterns. | Uses realtime event-driven updates. | Reduces unnecessary backend calls and rebuilds. |
| **Frame behavior** | Several jank frames appeared during key flows. | Fewer visible jank moments appeared after the optimizations. | Improves perceived smoothness and responsiveness. |
| **CPU activity** | GPS, timers, callbacks, and rendering appeared as relevant workload. | GPS/map-related execution is reduced over time. | Lowers unnecessary background processing. |

---

## 🧠 Final Justification

The implemented micro-optimizations improve the app by reducing unnecessary work without changing the main user-facing business logic.

First, stopping map tracking and location sharing earlier reduces GPS reads, network activity, UI rendering, CPU usage, and battery consumption once the map is no longer useful. Second, centralizing endpoints and remote access logic reduces duplicated request definitions and makes repeated backend operations more consistent and maintainable. Third, replacing periodic polling with realtime event-driven updates avoids unnecessary refresh cycles and updates the app only when relevant ride or reservation changes occur.

The profiling evidence collected before and after the implementation supports these decisions. Before optimization, Flutter DevTools showed GPS-related processing, asynchronous callbacks, rendering work, and several jank frames. After optimization, the new evidence shows a cleaner execution over time, reduced prolonged GPS/map behavior, and fewer visible slow-frame moments.

Therefore, the optimizations improved the app’s responsiveness, reduced unnecessary background work, and made the ride experience more efficient during the most important flows of the application.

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
| **What percentage of active payments are overdue, and how severe are those delays?** | **Type 2 - Direct User Experience Improvement** | This business question analyzes the payment flow inside the application by identifying how many active payments are overdue and how long those payments have been delayed. An active payment is defined as a payment whose state is either `PENDIENTE` or `POR_CONFIRMAR`. A payment is considered overdue when its `deadline` is earlier than the current timestamp. |
| **Are certain vehicle types, based on brand and model, associated with significant variations in trip ratings across the platform, and how strong is this relationship?** | **Type 4** | This business question analyzes whether vehicle characteristics, specifically brand and model, are related to differences in trip ratings across the platform. The goal is to understand whether vehicle-related data can provide business value by identifying vehicle types associated with better user experiences. If a strong relationship is found, the platform could use this insight to highlight higher-rated vehicle types, support strategic partnerships, or provide data-driven recommendations to improve ride quality. |
| **How many passengers have not yet paid for the trip?** | **Type 2 - Direct User Experience Improvement** | This business question identifies how many passengers still have pending payments for a trip. It helps improve the payment experience by allowing the app to show clear pending-payment reminders, help drivers identify unresolved payments, and reduce confusion during or after the trip payment process. |
| **What is the rating of a rider who reserves a driver's trip?** | **Type 2 - Direct User Experience Improvement** | This business question allows drivers to view the rating of a rider who has reserved a seat in their trip. By showing rider ratings from the driver's point of view, the app improves daily decision-making, increases transparency, and helps drivers feel more confident when managing reservations and accepting passengers. |
| **How many new users have we got in the last month?** | **Type 4** | This business question analyzes user growth by measuring how many new users registered on the platform during the last month. The result helps the business understand recent adoption trends, evaluate whether acquisition strategies are working, and use growth data to support business decisions such as marketing campaigns, partnerships, or expansion planning. |
| **Which trip type is offered more frequently by drivers: rides to the university or rides from the university?** | **Type 3** | This business question analyzes the distribution of ride offers by trip direction. By comparing how often drivers offer rides to the university versus rides from the university, the business can identify supply patterns and decide whether the app should adjust filters, recommendations, or incentives to balance ride availability across both trip types. |

---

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

Evidence:
<p align="center">
  <a href="https://github.com/user-attachments/assets/83a84173-473d-481b-9e75-f03498e7b9ef" target="_blank">
    <img 
      alt="Register EC." 
      src="https://github.com/user-attachments/assets/83a84173-473d-481b-9e75-f03498e7b9ef" 
      style="max-width: 100%; height: auto;"
      width=100
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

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

Evidence:
<p align="center">
  <a href="https://github.com/user-attachments/assets/be0c3bf7-977e-4551-bd4a-7cf9fcdca000" target="_blank">
    <img 
      alt="Home EC." 
      src="https://github.com/user-attachments/assets/be0c3bf7-977e-4551-bd4a-7cf9fcdca000" 
      style="max-width: 100%; height: auto;"
width=100
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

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

Evidence:
<p align="center">
  <a href="https://github.com/user-attachments/assets/373ce007-1346-4c15-a002-6c381e216b5c" target="_blank">
    <img 
      alt="Reservations EC." 
      src="https://github.com/user-attachments/assets/373ce007-1346-4c15-a002-6c381e216b5c" 
      style="max-width: 100%; height: auto;"
width=100
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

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

Evidence:
<p align="center">
  <a href="https://github.com/user-attachments/assets/17f7ded1-ebb2-4bf7-96f7-e83eb30e7241" target="_blank">
    <img 
      alt="Create Ride EC." 
      src="https://github.com/user-attachments/assets/17f7ded1-ebb2-4bf7-96f7-e83eb30e7241" 
      style="max-width: 100%; height: auto;"
width=100
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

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
### ⭐ Rating System

#### 🌐 Eventual Connectivity Strategy

The Rating system implements a conservative connectivity-aware design. When offline, the app preserves pending rating cards and draft form data locally, allowing users to view and fill out ratings without internet. However, the actual POST submission requires connectivity and is never queued for automatic retry.

When internet is lost, `TripViewModel.applyOfflineState()` restores pending rating cards from `pending_ratings.json` and `SessionManager`, but only if no active trip or reservation exists that would make the card stale. When connectivity returns, `loadTrips()` recalculates the real pending state from the backend.

| Relevant Component | Purpose |
|---|---|
| `NetworkHelper` | Observes connectivity changes and validates real internet access. |
| `TripViewModel` | Restores pending rating snapshots offline and refreshes from backend on reconnect. |
| `RatingViewModel` | Detects offline state and saves draft instead of submitting POST. |
| `pending_ratings.json` | Persists minimum data to reconstruct rating cards and screens offline. |
| `SessionManager` | Stores pending and skipped rating ride IDs per `authId`. |

```kotlin
networkHelper.observeNetworkChanges().collect { hasInternet ->
    handleNetworkState(hasInternet)
}
```

Evidence:
<p align="center">
  <a href="https://github.com/user-attachments/assets/55f09aae-e9e2-4da2-85f1-b868dd77e11f" target="_blank">
    <img 
      alt="Ratings EC." 
      src="https://github.com/user-attachments/assets/55f09aae-e9e2-4da2-85f1-b868dd77e11f" 
      style="max-width: 100%; height: auto;"
width=100
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

#### 💾 Local Storage Strategy

The Rating system uses two persistent JSON files to survive app restarts and connectivity loss. `pending_ratings.json` stores `PendingRatingDto` snapshots with the minimum data needed to show a rating card and open the form offline. `rating_drafts.json` stores `RatingDraftDto` entries with the user's in-progress scores, keyed by `authId + rideId + ratingType + targetUserId`.

For drivers rating multiple passengers, each passenger has an independent draft entry using their `riderId` as `targetUserId`, so switching between passengers preserves each individual score set.

| Relevant Component | Purpose |
|---|---|
| `LocalStorageManager` | Reads and writes `pending_ratings.json` and `rating_drafts.json`. |
| `PendingRatingDto` | Stores minimum snapshot data to reconstruct rating cards offline. |
| `RatingDraftDto` | Stores incomplete form scores per user, ride, type and target. |
| `SessionManager` | Persists pending and skipped ride IDs per `authId` via `SharedPreferences`. |
| `TripViewModel` | Saves pending snapshots before and after the ride finalization PATCH. |
| `RatingViewModel` | Saves draft on every score change and on offline submit attempt. |

```kotlin
// Driver snapshot is built BEFORE the PATCH to avoid timing issues
val preFinishDriverSnapshot = buildDriverPendingRatingSnapshot(...)
tripRepository.updateRideState(rideId, "FINALIZADO", token)
// If PATCH succeeds, persist the pre-built snapshot
localStorageManager.savePendingRating(preFinishDriverSnapshot)
```

#### ⚡ Caching Strategy

The Rating system uses two in-memory caches alongside persistent storage. `RatingDraftCache` provides fast RAM access to draft scores during the session, avoiding repeated JSON reads on every score change. `TripMemoryCache` stores the last known trip state and is the first fallback source when connectivity is lost, before falling back to `trip_state.json`.

| Cache Aspect | Implementation |
|---|---|
| Draft cache structure | `RatingDraftCache` singleton keyed by `authId-rideId-ratingType-targetUserId` |
| Trip cache structure | `TripMemoryCache` singleton storing full `TripUiState` snapshot |
| Invalidation | Explicit clearing on submit success, skip, new active trip, or session expiry |

| Relevant Component | Purpose |
|---|---|
| `RatingDraftCache` | Fast in-session RAM access to incomplete form scores. |
| `TripMemoryCache` | First offline fallback source for restoring trip and pending rating state. |
| `RatingViewModel` | Writes to both RAM cache and JSON file on every draft save. |

```kotlin
// Drafts are saved to both RAM and file simultaneously
RatingDraftCache.saveDraft(draft)
localStorageManager.saveRatingDraft(draft)
```

#### 🧵 Multi-threading Strategy

Rating operations use Kotlin coroutines to keep the main UI thread unblocked during data loading and submission. `RatingViewModel.loadRatingData()` launches within `viewModelScope` to query user, rider, driver and reservation data from repositories. `submitRating()` performs synchronous validations on the main thread first, then enters a coroutine only if all checks pass. All Retrofit calls inside `RatingService` and `TripService` run on `Dispatchers.IO`.

| Element | Implementation |
|---|---|
| Scope | `viewModelScope` |
| Dispatcher | `Dispatchers.IO` |
| Behavior | Asynchronous with synchronous pre-validation |

| Relevant Component | Purpose |
|---|---|
| `viewModelScope` | Ties coroutine lifecycle to the ViewModel; cancels automatically on destroy. |
| `Dispatchers.IO` | Runs Retrofit and repository calls off the main thread. |
| `RatingViewModel` | Validates scores synchronously, then launches coroutine for POST. |
| `RatingService` | Executes `rateDriver()` and `rateRider()` inside `withContext(Dispatchers.IO)`. |
| `TripViewModel` | Builds driver snapshot and performs ride state PATCH within `viewModelScope`. |

```kotlin
viewModelScope.launch {
    uiState = uiState.copy(isSubmitting = true)
    val success = ratingRepository.rateDriver(token, body)
    uiState = uiState.copy(isSubmitting = false)
}
```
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

Evidence:
<p align="center">
  <a href="https://github.com/user-attachments/assets/ea635218-a395-4d54-aeab-0a5221604eb0" target="_blank">
    <img 
      alt="Payments EC." 
      src="https://github.com/user-attachments/assets/ea635218-a395-4d54-aeab-0a5221604eb0" 
      style="max-width: 100%; height: auto;"
width=100
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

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
### 🌐 Eventual Connectivity Strategy

The Flutter application uses a connectivity-aware strategy based on `NetworkChecker`, which wraps `internet_connection_checker_plus` to validate real internet availability before executing remote operations.

This strategy is used to prevent failed backend requests, avoid blocked UI states, and provide clear offline feedback when a feature depends on Supabase or REST endpoints.

| Relevant Component | Purpose |
|---|---|
| `NetworkChecker` | Validates internet availability through `hasInternet` and exposes connectivity changes through `onInternetStatusChange`. |
| `DioClient` | Configures remote communication with Supabase REST and Edge Functions using Dio. |
| `SessionInterceptor` | Adds the current access token to requests and retries expired sessions after refreshing the JWT. |
| `ErrorHandler` | Converts Dio network and timeout errors into user-facing messages. |

#### Functionalities using this strategy

| Functionality | Strategy Applied |
|---|---|
| **Authentication and Registration** | Before loading registration zones, signing up, or logging in, the repository checks connectivity. If there is no internet, the flow returns a `NetworkFailure` instead of attempting a remote request. |
| **Create Ride** | `RidesOfflineSyncRepository` checks connectivity before publishing a ride. If the app is offline, it saves the ride form locally and informs the user that the form can be retried later. |
| **Payments** | `PaymentsRepositoryImpl` checks connectivity before loading or updating payments. If offline, it falls back to cached payment data when available. |
| **Ratings** | `RatingsCubit` checks connectivity before submitting driver or rider ratings. When offline, the rating draft remains stored locally and the submission is blocked until connection returns. |
| **Ride Map / Location Sharing** | `RideMapRepositoryImpl` checks connectivity before publishing or retrieving live locations. When offline, it displays cached positions if available. |
| **Performance Tracking** | `PerformanceTimeTracker` verifies connectivity before sending performance telemetry so analytics calls never interrupt user flows. |

#### Implementation details

The general pattern is:

```dart
if (!await networkChecker.hasInternet) {
  return const Left(NetworkFailure('No tienes internet.'));
}
```

For reactive connectivity, the app listens to internet changes:

```dart
networkChecker.onInternetStatusChange.listen(_handleInternetStatusChanged);
```

The most complete example is the Payments flow. `PaymentsCubit` listens to connectivity changes, shows the latest available cached information when offline, and automatically refreshes when the connection comes back.

```dart
_networkSubscription = networkChecker.onInternetStatusChange.listen(
  _handleInternetStatusChanged,
);
```

Additionally, `SessionInterceptor` improves connectivity resilience at the authentication layer. If a request fails because the JWT expired, the interceptor refreshes the session and retries the original request once.

| Connectivity Concern | Flutter Solution |
|---|---|
| No internet before remote request | `NetworkChecker.hasInternet` |
| Connectivity changes while screen is open | `NetworkChecker.onInternetStatusChange` |
| Expired access token | `SessionInterceptor` refreshes JWT and retries |
| Backend/network timeout | Dio error handling through `ErrorHandler` |
| Offline user feedback | Feature states such as `isOffline`, cached snapshots, and messages |

---

### 💾 Local Storage Strategy

The Flutter application uses local persistent storage for information that must survive app restarts, temporary connectivity loss, or navigation away from a form.

Two main mechanisms are used:

| Storage Mechanism | Used For |
|---|---|
| `FlutterSecureStorage` | Sensitive session data such as access and refresh tokens. |
| `Hive` | Local drafts, cached payments, cached map locations, and rating drafts. |

#### Functionalities using this strategy

| Functionality | Local Storage Strategy |
|---|---|
| **Authentication Session** | `SessionStorage` stores the Supabase access token and refresh token using `FlutterSecureStorage`. This allows the app to restore sessions securely after reopening. |
| **Registration Draft** | `SignupFormLocalStorage` stores incomplete registration form data in a Hive box named `signup_form_cache`. This prevents users from losing progress in the registration flow. |
| **Create Ride Draft** | `RideFormOfflineStorage` stores ride creation drafts and pending ride forms in Hive under `ride_form_cache`. This supports retrying ride publication after connectivity problems. |
| **Ratings Drafts** | `RatingsDraftStorage` stores unfinished rating data in Hive under `ratings_drafts`, allowing users to recover incomplete rating forms. |
| **Payments Offline Access** | `PaymentsCacheStorage` stores the last successfully loaded payments by driver or rider id in Hive under `payments_cache`. |
| **Ride Map Locations** | `RideMapLocationCache` stores the latest known ride locations by ride id in Hive under `ride_map_location_cache`. |

#### Implementation details

Session data is stored separately from general app cache because it is sensitive:

```dart
await _storage.write(key: _accessTokenKey, value: accessToken);
await _storage.write(key: _refreshTokenKey, value: refreshToken);
```

Form drafts and feature snapshots use Hive because the data is structured, lightweight, and needs fast local reads:

```dart
await _box.put(_draftKey, formData);
```

Payments are persisted by role-specific keys:

```dart
String _key(String prefix, int id) => '$prefix:$id';
```

This allows the app to store different payment snapshots for driver and rider views without mixing data.

| Local Data | Storage Class | Persistence Scope |
|---|---|---|
| Access and refresh tokens | `SessionStorage` | Across app restarts, secure storage |
| Registration draft | `SignupFormLocalStorage` | Across app restarts |
| Create ride draft | `RideFormOfflineStorage` | Across app restarts and offline retries |
| Rating draft | `RatingsDraftStorage` | Across app restarts |
| Payment snapshots | `PaymentsCacheStorage` | Across app restarts |
| Last map locations | `RideMapLocationCache` | Across app restarts |

---

### 🧵 Multi-threading Strategy

Flutter does not use Kotlin-style coroutines or explicit background dispatchers in this project. Instead, the application relies on Dart's asynchronous execution model using `Future`, `async` / `await`, `Timer`, `StreamSubscription`, and non-blocking Cubit state updates.

This keeps network calls, storage operations, location requests, and notification triggers from blocking the UI thread.

| Element | Implementation |
|---|---|
| Asynchronous operations | `Future`, `async`, `await` |
| Reactive state management | `flutter_bloc` Cubits and immutable state updates |
| Periodic background refresh | `Timer.periodic` |
| Connectivity observation | `StreamSubscription<bool>` |
| Fire-and-forget side effects | `unawaited(...)` |
| Explicit isolates | Not used in the current implementation |

#### Functionalities using this strategy

| Functionality | Multi-threading / Async Behavior |
|---|---|
| **Authentication** | Login, signup, session verification, draft persistence, and performance tracking are executed asynchronously. UI state changes are emitted through `AuthCubit`. |
| **Create Ride** | Initial vehicle and zone loading uses `Future.wait` to fetch independent data concurrently. Ride submission and offline draft saving are asynchronous. |
| **Payments** | Loading driver and rider payments, updating payment states, notifications, connectivity refreshes, and offline retry checks are all asynchronous. |
| **Ride Map** | Location retrieval, location publishing, map data refresh, and nearby-driver notifications run asynchronously. A periodic timer refreshes map data every 20 seconds. |
| **Ratings** | Draft loading/saving and rating submissions are asynchronous. Submissions are blocked when already in progress to avoid duplicate sends. |
| **Performance Tracking** | Uses `unawaited(...)` so analytics telemetry never blocks login or ride creation flows. |

#### Implementation details

Create Ride loads vehicles and zones in parallel:

```dart
final results = await Future.wait([
  repository.getVehiclesByDriver(_driverId),
  repository.getZones(),
]);
```

Ride Map uses a periodic timer to refresh location data without requiring manual user interaction:

```dart
_realtimeTimer = Timer.periodic(_realtimeRefreshInterval, (_) {
  _runRealtimeRefresh(() => loadRiderRideMap(...));
});
```

Payments uses a retry timer while offline and prevents overlapping refreshes:

```dart
if (_isOfflineRetryRunning || isClosed) {
  return;
}
```

Several flows use `unawaited(...)` for non-critical side effects:

```dart
unawaited(
  performanceTimeTracker.track(...),
);
```

| Async Concern | Flutter Solution |
|---|---|
| Avoid blocking UI during requests | `async` / `await` repository calls |
| Load independent data together | `Future.wait` |
| Periodically refresh map/payment data | `Timer.periodic` |
| React to connectivity changes | `StreamSubscription<bool>` |
| Avoid duplicate concurrent operations | Boolean guards such as `_isRealtimeRefreshRunning` and `_isOfflineRetryRunning` |

---

### ⚡ Caching Strategy

The app uses a combination of HTTP response caching, persistent Hive-backed caches, and in-memory caches.

This strategy reduces repeated remote requests, keeps recent information available during connectivity issues, and improves perceived responsiveness in screens such as Payments and Ride Map.

| Cache Type | Implementation | Purpose |
|---|---|---|
| HTTP cache | `DioCachePlusInterceptor` | Enables request-level caching when explicitly configured. |
| Persistent feature cache | Hive boxes | Stores feature snapshots across app restarts. |
| In-memory cache | Maps and Sets inside Cubits/widgets | Avoids repeated work during the same session. |

#### Functionalities using this strategy

| Functionality | Caching Strategy |
|---|---|
| **Zones / Registration Data** | `AuthDataSourceRemoteSupabase.getZonesRows()` enables Dio cache for six hours using `setCachingWithDuration`. |
| **Payments** | `PaymentsCacheStorage` stores the last successfully loaded payments. `PaymentsRepositoryImpl` returns cached data when the app is offline. |
| **Ride Map** | `RideMapLocationCache` stores recent locations by ride id and returns them when the network is unavailable or the server fails. |
| **Ride Map Marker Rendering** | `RideMapPanel` keeps generated marker images in `_markerImageCache` to avoid recreating the same marker bitmap repeatedly. |
| **Ride Map Location Publishing** | `RideMapCubit` stores `_lastPublishedLocations` and only publishes a new location if the user moved at least 20 meters, reducing unnecessary network writes. |
| **Payments Notifications** | `PaymentsCubit` stores known payment states in memory to detect meaningful transitions and avoid repeated notifications. |
| **Nearby Driver Notifications** | `RideMapCubit` stores `_nearbyNotifiedRideIds` to prevent duplicate nearby-driver alerts for the same ride. |

#### Implementation details

The global Dio client installs the cache interceptor, but cache usage is opt-in:

```dart
dio.interceptors.add(
  DioCachePlusInterceptor(
    cacheAll: false,
    commonCacheDuration: const Duration(hours: 1),
  ),
);
```

Zones are explicitly cached for six hours:

```dart
options: Options().setCachingWithDuration(
  enableCache: true,
  duration: const Duration(hours: 6),
),
```

Payments use persistent cache as an offline fallback:

```dart
final cachedPayments = cacheStorage.getRiderPayments(riderId: riderId);
return Right(PaymentsSnapshot(payments: cachedPayments, isFromCache: true));
```

Ride Map stores recent locations and calculates distances from cached data when offline:

```dart
cache.getLocations(rideId: rideId)
```

The marker bitmap cache avoids repeated canvas rendering:

```dart
final cached = _markerImageCache[cacheKey];
if (cached != null) {
  return cached;
}
```

Location publishing also behaves like a small in-memory cache. The app compares the new GPS position with the last published one and skips the remote update if the movement is below 20 meters:

```dart
if (distanceMeters < _minimumPublishDistanceMeters) {
  return const Right(null);
}
```

| Cached Data | Cache Location | Invalidation / Refresh |
|---|---|---|
| Zones | Dio HTTP cache | Six-hour duration |
| Payments | Hive `payments_cache` | Updated after successful remote load |
| Ride locations | Hive `ride_map_location_cache` | Updated after successful location fetch |
| Marker images | In-memory `_markerImageCache` | Lives during widget lifecycle |
| Last published locations | In-memory `_lastPublishedLocations` | Lives during Cubit lifecycle |
| Payment state transitions | In-memory `_knownDriverPaymentStates` / `_knownRiderPaymentStates` | Rebuilt after each successful payment load |

---

## 🎥 Ethics And Reflection Video

[Click here to watch the Ethics Video](https://youtu.be/2df7YhNcGtU)


