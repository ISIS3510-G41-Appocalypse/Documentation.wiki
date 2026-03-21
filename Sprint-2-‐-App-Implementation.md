# 🧩 Sprint 2 – App Implementation

## 📄 Overview

During this sprint, we began by defining the business questions we aimed to answer, along with the corresponding functional requirements needed to support them. We ensured alignment with the project guidelines by incorporating features that leverage device sensors, an analytics engine, and user interface components. As a team, we proposed an initial architectural design and iteratively refined it throughout the implementation process. Along the way, we encountered several challenges and unforeseen issues that required us to adapt our approach and incorporate additional architectural patterns. After multiple iterations, we converged on a consolidated architecture and proceeded with the implementation of our solution across both Flutter and Kotlin platforms.

---

## 📊 1️⃣ Business Questions (BQs)



| # | Question | Type | Endpoint Used | Rationale |
|---|----------|------|---------------|-----------|
| 4 | How many passengers have not yet paid for their trip? | Type 2 | GET /reservations, GET /payments | This is a Type 2 question because its answer is meant to be presented to the user inside the app and directly improve the driver's daily experience by showing pending payments. It is not telemetry for developers (Type 1), nor a feature adoption question (Type 3), nor a question aimed at third parties or business profit (Type 4). |
| 5 | What percentage of reservations have been canceled by a driver? | Type 2 | GET /reservation_cancellations, GET /reservations | This is a Type 2 question because its answer is intended to help riders make better decisions during normal app usage by informing them about driver reliability. The information is consumed by the end user in the interface, so it fits direct user experience improvement rather than telemetry, feature analysis, or third-party business value. |
| 11 | What is the profile of drivers with the highest number of trips completed? | Type 4 | GET /drivers, GET /rides, GET /users, GET /vehicles | This is a Type 4 question because it really could provide other areas of the organization or perhaps marketers to gain insights on what users are really engaging with the app and that could be usefull int terms of rewards, ad promotions etc. We could argue that it is potentially a type 2 question but in the current time we do not plan on giving out this information to users throught the interface.|
| 6 | What percentage of reservations have been cancelled by a passenger? | Type 2 | GET /reservation_cancellations, GET /reservations | This is a Type 2 question because its answer is intended to help drivers in their day-to-day interaction with the app by showing rider reliability before accepting or prioritizing reservations. Since the answer is useful directly in the interface for the end user, it fits Type 2 instead of telemetry, feature analysis, or third-party data monetization. |
| 14 | What is the average rating of drivers? | Type 2 | GET /drivers, GET /rates_driver | This is a Type 2 question because its answer is directly useful to users inside the app, helping riders evaluate driver quality before choosing a trip. The information is consumed through the interface and improves in deciding whether to take a trip or not.|
| 15 | What is the average rating of riders? | Type 2 | GET /riders, GET /rates_rider | Same as the previous one, this is a Type 2 question because its answer is directly useful to users inside the app (drivers in this case), helping evaluate rider reliability during normal app usage. In this way they can decide if they want to accept a users reservation query or not. |
| 16 | What is the cancellation risk of a driver? | Type 2 | GET /drivers | This is a Type 2 question because its answer is meant to be shown directly to riders in the app to help them choose a mor reliable driver. It is supported directly by the drivers endpoint, which already exposes the attribute cancellation_odds, so the app can consume that information without requiring additional analytics processing. |
| 17 | What is the current state of a ride? | Type 2 | GET /rides | This is a Type 2 question because its answer is directly consumed by users (riders or drivers) in the app interface to understand the realtime status of a trip ( OFERTADO, EN_CURSO, FINALIZADO). It supports normal app usage and is directly callable from the rides endpoint. |
| 18 | What is the current state of a reservation? | Type 2 | GET /reservations | This is a Type 2 question users are meant to look at it through the sceen (drivers or riders) in the app interface to understand the status of a reservation (e.g., PENDIENTE, ACEPTADA, CANCELADA). It supports normal app interaction and is directly retrievable from the reservations endpoint. |
| 19 | What is the number of available seats in a vehicle? | Type 2 | GET /vehicles | This is a Type 2 question because it is meant to be consumed by users in the app when deciding whether to join a ride. It improves the user experience by showing availability in real time, and it can be directly retrieved from the vehicles endpoint through the number_slots. It might help to decide whether to take a route or not. |





---

## ⚙️ 2️⃣ Implemented Functionalities


| # | Feature | Description | 
|---|---------|-------------|
| 1 | Authentication (Session Token) | Secure user authentication is implemented using session tokens, allowing persistent login and protected access to app features. |
| 2 | Sensor Usage (GPS) | The application uses the device’s GPS sensor to share the driver’s real-time location, enabling accurate coordination of pickup points. |
| 3 | Context-Aware Feature | Integration with Google Maps allows the app to provide location-based functionality and recommend optimal routes based on the user’s context. |
| 4 | Smart Feature | The system automatically updates user ratings and recommends drivers with higher scores, improving decision-making for passengers. |
| 5 | Backend Integration | The app connects to backend services to retrieve currently available rides, ensuring up-to-date information for users. |
| 6 | Type 2 Question | Users can view driver ratings, name price and other trip details to make informed decisions when selecting a ride, directly supporting decision oriented queries. |


---

## 📈 3️⃣ Analytics Pipeline

###  Rating Processing Pipeline

This diagram represents how user-submitted ratings are processed and used to update another's user overall score.
The process starts with a user rating input, which is broken down into four categories: communication, punctuality, behavior, and trip safety. It is important to note that **trip safety applies only to drivers**, as it evaluates the driver’s responsibility during the ride.
The rating is then sent to the computation engine, where the system retrieves the driver’s current rating and calculates a new average by combining past data with the new input.
Finally, the system updates the driver’s rating, ensuring a consistent and incremental representation of performance over time.
This pipeline guarantees consistency, incremental updates, and a fair representation of driver performance over time.

### Diagram
<img width="2000" height="400" alt="image" src="https://github.com/user-attachments/assets/69204d2d-44a4-4eb3-9321-245ce43b9eba" />


---

## 🏗️ 4️⃣ Architecture

### Diagram

#### Mulit Platform Architecture 
This diagram shows the architecture of our application, composed of two client apps: **KotlinApp** and **FlutterApp**. Both communicate with the **App Service API**, which connects them to **Supabase**, our backend for data storage, authentication, and core logic.In addition, both apps integrate with the **Google API** to provide location based features such as maps and route recommendations.

Overall, the mobile apps act as clients, the App Service API as an intermediary layer, Supabase as the backend, and Google API as an external service, enabling a scalable and context-aware multi-platform solution.Hence this architecture is an implementation of the **Call-Return** style viewed in class, as a major descriptor for our high level architecture. 
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/a896b355-8368-4281-be09-52fe4daed4b3" />


#### Applicatoin Architecture
This is a higher level diagram of our application architecture. We chose this architecture to decouple UI, business logic, and data access, enabling scalability, easier testing, and flexibility to integrate external services like payments, sensors, and analytics without impacting the UI layer.

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/68bc8654-c686-4d76-a8af-b5a62e49789c" />



#### Lower level class implementation

This component diagram shows the **Happy Ride** architecture based on MVVM and layered design to achieve clear separation of concerns. This structure was chosen to keep the UI independent from business logic and data sources, improving maintainability and scalability.
The domain layer centralizes core application rules, while the data layer abstracts access to remote and local sources, enabling flexibility and easier integration with external services. The core layer handles cross-cutting concerns like authentication, analytics, and sensors, supporting context-aware and smart features.
Overall, this architecture allows the app to evolve, integrate new services, and answer business questions without tightly coupling components.


<img width="2554" height="350" alt="image" src="https://github.com/user-attachments/assets/08a7e889-2954-488f-9bf4-e822b08e6f32" />



### Patterns

**MVVM** — Used to separate the UI from presentation logic and state management. — Applied between views and viewmodels in the presentation layer.

**Repository Pattern** — Used to abstract data access and hide whether data comes from backend, local storage, or external services. Applied in repositories between the domain layer and the data layer.

**Application Service** — Used to encapsulate business actions and centralize application logic. We used it in domain for operations such as booking rides, canceling, paying, tracking, and rating.

**Dependency Injection** — Used to provide dependencies in a controlled way, improving testability and decoupling.  When injecting repositories, services, and managers into ViewModels and other components.

**Observer** — Used to automatically update the UI when the state changes. Applied in Compose with ViewModels, where the UI observes state and recomposes.

**Facade** — Used to simplify access to complex subsystems through a unified interface. You can see it in components such as AuthManager, ApiClient, LocationProvider, or AnalyticsTracker.

**Singleton** — Used to ensure a single shared instance of a component across the application. Mositly used in the service folder for APIclients SupaBaseClient object is an example of this implementation. 


**Factory / ViewModelFactory** — Used to create objects with their dependencies already resolved. Instantiating ViewModels with inyection dependencies, this was a Kotlin must in order to extend the class ViewModel().



[App Architecture Guide Used In the App Implementation](https://docs.flutter.dev/app-architecture/guide)


---

## 🖥️ 6️⃣ Views (GUI)

In the following images, several of the screens implemented during this sprint are presented. First, to address the authentication requirement, we developed a login flow that maintains visual consistency with the designs from previous sprints. This includes an initial welcome screen and a pop-up login card that appears when the user selects the login option, ensuring a smooth and intuitive transition. Additionally, we implemented the home screen, which displays ride offers through structured cards and allows users to either publish a new ride or browse available options from other drivers. Finally, we designed and implemented a ride creation form, where users can specify key details such as origin, destination, time, and price, enabling them to offer rides in a clear and standardized way.

### Kotlin Implementation

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/7127d675-4961-4765-9aa0-fddc84e6b6ce" />


### Flutter implementation

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/7c13eac7-c3b2-47a1-a81a-91fc6bfa97f0" />


---

## 🎥 7️⃣ Video Reflection

https://youtu.be/3P2SHwU-EK0


[Video Reflection](https://youtu.be/3P2SHwU-EK0)

---
