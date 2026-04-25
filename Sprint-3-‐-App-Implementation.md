# Sprint 3

## 1. 🛠️ Implemented Features
- lista completa (Sprint 2 + Sprint 3)

### Map related features

#### 1. **Map Integration**

This feature integrates the Mapbox SDK into the application, enabling an interactive map interface where users can navigate, zoom, and visualize spatial data directly within the app.

_NOTE: since our emulator coordinates are located Google office, when the sensor is used, it shows its "emulated" coordinates but in a regular phone shows its location_


<img width="800" alt="image" src="https://github.com/user-attachments/assets/5ebb664b-0a59-41d4-98a6-1e31118bac9a" />

#### 2. **Real-Time User Location Display**

This feature allows the application to display the user’s current location in real time using GPS data, providing accurate positioning and improving spatial awareness during ride coordination.

<img width="800" alt="WhatsApp Image 2026-04-23 at 7 53 28 PM" src="https://github.com/user-attachments/assets/39290da7-746c-4826-bb68-149c235371ab" />

#### 3. **Distance Calculation**

This feature calculates the distance between the user and other riders or drivers based on their geographic coordinates, displaying the result in meters to support better decision-making and coordination. 

_NOTE: since our emulator coordinates are located Google office, when the sensor is used, it seems like we are extremely far_

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3d6c9d0c-712e-4e61-a6a7-4c477a3a4a79" />

#### 4. **Toggle Share Location (Privacy Control)**

This feature allows users to toggle their location sharing on or off, giving them full control over their visibility on the map. It ensures that users can protect their privacy and decide when their real-time location is shared with others. Providing an answer to bussiness question number 8. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e8907584-6f9d-4e26-8582-866aaf880853" />

---

### Home Related Features

#### 1. **Filter Rides**  
This feature allows users to filter available rides based on different criteria such as time, location, or preferences. It helps users quickly find rides that best match their needs, improving efficiency and reducing the time spent browsing. Filters can be reset or changed. Validations apply for several of the fields. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c8ea3ef9-2e6c-49e0-afe8-aed9aed5c240" />

#### 2. **Show Highest Ranking Driver**  
This feature highlights the driver with the highest rating among available options. It provides users with a quick and reliable choice, increasing trust and helping them make faster decisions. Also it includes extra info like the cancelation risk, which answers bussiness question 3. Here you can see a comparison between lewis hamilton and Juan Diego, **where the best driver gets stacked over the other**. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/10e95e06-c224-4ecf-b0ff-085711c0b4c9" />

#### 3. **Book a Ride**  
This feature allows users to reserve a seat in a selected ride. It connects the rider with the driver and confirms participation, making the coordination process structured and seamless. Also it blocks reservation buttons so that the ride does not get to book several rides. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/08dafd0a-1a04-4fc0-9eeb-58590dbf1c28" />

--- 

### Trip Related Funcionalities

#### 1. **Accept or Reject Rider from Ride**  
This feature allows drivers to manage incoming ride requests by accepting or rejecting passengers. It gives drivers control over who joins their ride, improving safety and overall experience.


<img width="306" height="306" alt="image" src="https://github.com/user-attachments/assets/0a0ee34c-8095-4066-badd-733e36cc39a2" />


#### 2. **What Percentage Has Been Cancelled from the User**  
This feature calculates the percentage of rides that a user has cancelled based on their history. It provides a reliability indicator that helps other users assess risk when interacting with them. Providing an answer for bussiness question number 4. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6f03270f-2a21-4f5c-ab01-f37fa6f89edf" />


#### 3. **Begin a ride or cancel it** 
This feature allows a driver to change the status of a ride. This is useful to know what users finally arrived and what users didn't. Also In necessary, it allows the driver to cancel a ride (terms and conditions apply).


<img width="500" height="1000" alt="WhatsApp Image 2026-04-24 at 8 28 58 PM" src="https://github.com/user-attachments/assets/5e8a4137-b07e-4e6d-8591-2d6d508b6c69" />

 


---

## 🧠 Business Questions (Sprint 3)

| # | Business Question | Type | Rationale |
|---|------------------|------|----------|
| 1 | What is the rating of a driver? | Type 2 | This question is consumed directly by the user and represents a core service of the application, as it allows users to evaluate the reliability of a driver based on historical data such as punctuality and behavior. It improves user experience by supporting decision-making when selecting a ride, reducing uncertainty and increasing trust in the platform. |
| 2 | How far is my driver from me right now? | Type 2 | This question provides real-time or approximate distance information using GPS data, which is directly consumed by the user during ride coordination. It is a service embedded in the application that improves the user experience by reducing uncertainty at pickup points and enabling better time management. |
| 3 | What are the cancellation odds of a driver? | Type 2 | This question is presented to users as part of the app’s service, allowing them to estimate the likelihood of a driver canceling based on historical behavior. It enhances the user experience by enabling more informed decisions and reducing exposure to unreliable drivers. |
| 4 | What are the cancellation odds of a rider? | Type 2 | This question is consumed by drivers within the app to evaluate the risk associated with accepting certain passengers. It is a service that improves the overall system experience by helping drivers avoid unreliable riders, increasing efficiency and fairness in ride allocation. |
| 5 | How many times has my app been accessed? | Type * | This question combines elements of user-facing insights and internal analytics, making it a mixed-purpose question. While it can be consumed by developers to understand engagement patterns, it can also be presented to users as feedback about their activity. Its impact lies in improving both system understanding and user awareness, though it does not directly enhance immediate decision-making like Type 2 questions. |
| 6 | How many users are actively using the map feature? | Type 4 | This question is consumed by developers or external stakeholders to understand how the map functionality is being used within the application. It is based on aggregated usage data, such as active users over time, and is typically visualized through dashboards like the one shown in the Maps analytics view. Its impact lies in supporting product decisions, feature prioritization, and potential optimization or monetization strategies, rather than directly improving the user experience in the moment. |
| 7 | How many available seats are there? | Type 2 | This question is directly consumed by users when selecting a ride, as it provides real-time information about seat availability. It improves the user experience by enabling informed decisions and avoiding overbooking or failed reservations. |
| 8 | How many riders are sharing their location? | Type 2 | This question is consumed by users within the map interface, as it reflects how many participants are actively sharing their real-time location. It enhances situational awareness and coordination, especially during ride pickup and tracking. |

### Extra Views 
**These are dashboards for the non type 2 questoins**

BQ5

<img width="800" height="457" alt="image" src="https://github.com/user-attachments/assets/0a20104f-3972-4e4a-8539-614f0eff71e0" />


BQ6

<img width="800" alt="image" src="https://github.com/user-attachments/assets/ce3bd559-2350-45c7-8aea-7910e9599225" />


---

## 3. 🌐 Eventual Connectivity




### Auth – Eventual Connectivity

<img width="787" height="1037" alt="image" src="https://github.com/user-attachments/assets/c3da01fe-31cd-40f4-81e7-2838a48cceb9" />


**Scenarios handled:**  
- No connectivity (user has no internet access)  
- Timeout (server does not respond in time)  

**Strategy implemented:**  
We implemented a connection check strategy before and during the authentication request. The system verifies whether the device has an active internet connection and also handles request failures such as timeouts, ensuring that connectivity issues are explicitly detected instead of being treated as generic errors.

**App behavior:**  
- If there is no internet connection, the app immediately informs the user that the login cannot be performed due to lack of connectivity.  
- If a timeout occurs, the app notifies the user that the request failed due to network instability and allows them to retry.  
- In both cases, the app avoids proceeding with the authentication flow and provides clear feedback to the user.  

**Justification:**  
This approach follows the eventual connectivity principle by assuming that connectivity is not guaranteed at all times. By explicitly checking the connection and handling failures such as timeouts, the system prevents misleading error messages and avoids confusing connectivity issues with functional errors. This improves clarity, reduces user frustration, and ensures that the authentication process behaves consistently under unstable network conditions.


### Home – Eventual Connectivity



**Scenarios handled:**  
- Blocked Application  
- Stuck Progress Notification  
- Non-informative Message  
- Lost Functionality  
- Redirection without Connectivity Check  

**Strategy implemented:**  
We implemented a connection status verification strategy using a connectivity check before executing any action that requires internet, as well as informative messages to communicate failures clearly to the user. Additionally, we prevent navigation to functionalities that depend on connectivity when the device is offline.

**App behavior:**  
- The app does not attempt to execute booking or publishing actions if there is no connection.  
- No loading indicators are triggered when connectivity is unavailable, avoiding indefinite waiting states.  
- The user receives a clear message explaining that an internet connection is required.  
- The system prevents navigation to actions that cannot be completed without connectivity.  

**Justification:**  
This solution directly addresses key connectivity anti-patterns described in the design guidelines. By verifying the connection status before executing any action, the system avoids a *Blocked Application*, where the app freezes due to failed requests. It also prevents *Stuck Progress Notifications*, since no loading process is triggered without connectivity. The use of clear and user-friendly messages eliminates *Non-informative Messages*, ensuring the user understands what is happening and what to do next. Furthermore, by blocking actions that depend on connectivity, the app avoids *Lost Functionality*, where features silently fail, and *Redirection without Connectivity Check*, where users are taken to non-functional screens. This results in a predictable, transparent, and robust user experience under unreliable network conditions.


### Create Ride – Eventual Connectivity

<img width="650" height="700" alt="image" src="https://github.com/user-attachments/assets/73e6894c-0122-4c18-b485-cdfe3fc53a5e" />


**Scenarios handled:**  
- Lost User Content  
- Non-informative Message  

**Strategy implemented:**  
We implemented a connection status verification strategy combined with informative messages and a temporary caching mechanism using an ArrayMap to store user input data locally while filling the form.

**App behavior:**  
- If the user loses connectivity while filling the create ride form, the app detects the issue and warns the user immediately.  
- The information already entered in the form is preserved locally and not lost.  
- The user can continue interacting with the form and complete the process once connectivity is restored.  

**Justification:**  
This solution directly addresses the *Lost User Content* antipattern by ensuring that user input is not lost when connectivity issues occur during form interaction. Additionally, by providing a clear warning message, it avoids the *Non-informative Message* antipattern, ensuring that users understand what is happening and what actions they can take. The use of temporary caching through an ArrayMap allows the app to maintain state locally, preventing data loss and improving the overall reliability and user experience under unstable network conditions.





---


## 4. Local Storage Strategy


## 4. Local Storage Strategy

#### Data saved? 

We store the session token locally on the device after a successful authentication. This token represents the authenticated state of the user and allows the app to identify the user in subsequent requests without requiring them to log in again. The token is a lightweight piece of data that does not include sensitive personal information directly, but it is critical for maintaining the user session. By storing it locally, the app can persist the login state even if the app is closed or the device temporarily loses connectivity.

#### How?
The session token is stored using a local storage mechanism within the app, allowing it to be accessed whenever needed during the app lifecycle. When the user logs in, the token is saved immediately, and when the app is opened again, the system checks for the existence of this token to determine whether the user is already authenticated. If the user logs out, the token is cleared from local storage to ensure that the session is properly terminated. This approach ensures controlled access to the token while maintaining a simple and efficient storage strategy.

#### Rationale
The main reason for storing the session token locally is to improve user experience and reduce unnecessary authentication requests. Without this mechanism, users would need to log in every time they open the app, which would be inefficient and frustrating. Additionally, storing the token locally allows the app to function more smoothly under unstable connectivity conditions, as it avoids repeated dependency on network calls for authentication. This strategy also aligns with performance optimization principles, reducing latency and server load while maintaining a consistent and seamless user experience.


---


## 5. Caching Strategy

### Catching Strategy - User locations

#### What do you cache  

We cache the last known locations of users (drivers and riders) displayed on the map. This data is stored in memory using in-app data structures (such as maps/dictionaries), allowing fast access, processing, and rendering without needing to request data from the backend every time. The cached information includes coordinates and identifiers required to display markers on the map.

#### When do you cache  

We follow a **Network falling back to cache** strategy. When the app has connectivity, it retrieves the most up-to-date location data from the backend and updates both the UI and the cache. When connectivity is lost, the system falls back to the cached data, ensuring that previously retrieved information is still available. The cache is refreshed whenever new data is successfully fetched from the network.

#### Why do you cache  

This strategy is implemented to prevent connectivity-related issues such as *Blank Map* or *Lost Content*, where no data is shown due to lack of internet. By using a cache, the app maintains continuity and avoids empty UI states. Additionally, caching reduces load on the backend and improves performance, as data does not need to be fetched repeatedly. According to the caching strategies described in the course material, using a fallback mechanism ensures that users always have access to meaningful information, even under unstable network conditions. :contentReference[oaicite:0]{index=0}



### 5. Caching Strategy - Create Ride Form

#### What do you cache  

We cache the user input data entered in the “create ride” form. This includes fields such as origin, destination, time, and ride details. The data is stored temporarily in memory using in-app data structures (such as an ArrayMap), allowing the system to retain user input while the form is being completed.

#### When do you cache  

We follow an **Offline First** approach for this interaction. As the user types or modifies fields in the form, the data is immediately stored locally in memory. If connectivity is lost during the process, the cached data remains available and can be reused. Once the ride is successfully created and sent to the backend, the cached data is cleared.

#### Why do you cache  

This strategy is implemented to prevent the *Lost User Content* antipattern, where user input is lost due to connectivity issues. By caching form data locally, the app ensures that user effort is preserved even under unstable network conditions. Additionally, this approach improves user experience by allowing continuity in interaction without forcing the user to restart the process. According to the course material, temporary caching and offline-first strategies are effective when handling user-generated data that must not be lost, especially in environments with intermittent connectivity. :contentReference[oaicite:0]{index=0}

---


## 6. Multi-threading Strategy

For this sprint, we used Kotlin coroutines n Isolates for flutter mainly for database and API access operations. Many features in the app require communication with backend services, such as authentication, retrieving user data, obtaining driver information, or updating ride-related information. These operations should not block the UI thread, because the interface could freeze while waiting for a network response. To avoid that, we used suspend functions and coroutine scopes, allowing the app to keep responding while requests are executed asynchronously.

In the authentication example, the repository exposes the login operation as a `suspend fun`. This means the function can be paused while waiting for the backend response without blocking the entire thread. In other words, the app does not keep the UI frozen while the login request is being processed.

<img width="750" height="324" alt="image" src="https://github.com/user-attachments/assets/a76f19bd-1525-4f95-b48c-8e46377626e1" />

The login process is executed inside `viewModelScope.launch`. This creates a coroutine tied to the lifecycle of the ViewModel. Inside that coroutine, the app starts the loading state, calls the repository login function, waits for the result, and then updates the UI state depending on whether the login was successful or not. The same structure is used as a model for other API-related operations in the app.

<img width="809" height="293" alt="image" src="https://github.com/user-attachments/assets/238f35dc-a056-46c3-86b4-d2601809f396" />


Main coroutine components in this example:

- **Scope:** `viewModelScope`  
  The coroutine lives inside the ViewModel. If the ViewModel is destroyed, the coroutine is cancelled too. This prevents unnecessary background work and helps avoid memory leaks.

- **Mode:** `launch`  
  The coroutine is started in a fire-and-forget style. It is useful here because the result is handled inside the coroutine by updating state variables such as `isLoading`, `loginError`, `sessionToken`, and `isLoggedIn`.

- **Dispatcher:** implicit Main dispatcher through `viewModelScope`  
  In this case, `viewModelScope.launch` runs from the ViewModel context and is safe for updating UI-related state. The suspended repository call allows the network request to be executed asynchronously without freezing the interface. For backend/API operations, this follows the idea of keeping long-running work away from blocking the main UI flow.

Additionally, the login request is wrapped with `withTimeoutOrNull(15000)`. This prevents the coroutine from waiting indefinitely for a backend response. If the server does not respond within the defined time, the operation returns `null`, and the app can show an appropriate error message instead of getting stuck in a loading state.







---

## 7. Ethics 

- Video