# Sprint 3

## 1. 🛠️ Implemented Features
- lista completa (Sprint 2 + Sprint 3)

### Map related features

1. **Map Integration**

This feature integrates the Mapbox SDK into the application, enabling an interactive map interface where users can navigate, zoom, and visualize spatial data directly within the app.

<img width="816" height="816" alt="image" src="https://github.com/user-attachments/assets/5ebb664b-0a59-41d4-98a6-1e31118bac9a" />

2. **Real-Time User Location Display**

This feature allows the application to display the user’s current location in real time using GPS data, providing accurate positioning and improving spatial awareness during ride coordination.


<img width="825" height="860" alt="WhatsApp Image 2026-04-23 at 7 53 28 PM" src="https://github.com/user-attachments/assets/39290da7-746c-4826-bb68-149c235371ab" />

3. **Distance Calculation**

This feature calculates the distance between the user and other riders or drivers based on their geographic coordinates, displaying the result in meters to support better decision-making and coordination. 

_NOTE: since our emulator coordinates are located Google office, when the sensor is used, it seems like we are extremely far_

<img width="824" height="803" alt="image" src="https://github.com/user-attachments/assets/3d6c9d0c-712e-4e61-a6a7-4c477a3a4a79" />

4. **Toggle Share Location (Privacy Control)**

This feature allows users to toggle their location sharing on or off, giving them full control over their visibility on the map. It ensures that users can protect their privacy and decide when their real-time location is shared with others.

<img width="575" height="378" alt="image" src="https://github.com/user-attachments/assets/e8907584-6f9d-4e26-8582-866aaf880853" />












## 🧠 Business Questions (Sprint 3)

| # | Business Question | Type | Rationale |
|---|------------------|------|----------|
| 1 | What is the rating of a driver? | Type 2 | This question is consumed directly by the user and represents a core service of the application, as it allows users to evaluate the reliability of a driver based on historical data such as punctuality and behavior. It improves user experience by supporting decision-making when selecting a ride, reducing uncertainty and increasing trust in the platform. |
| 2 | How far is my driver from me right now? | Type 2 | This question provides real-time or approximate distance information using GPS data, which is directly consumed by the user during ride coordination. It is a service embedded in the application that improves the user experience by reducing uncertainty at pickup points and enabling better time management. |
| 3 | What are the cancellation odds of a driver? | Type 2 | This question is presented to users as part of the app’s service, allowing them to estimate the likelihood of a driver canceling based on historical behavior. It enhances the user experience by enabling more informed decisions and reducing exposure to unreliable drivers. |
| 4 | What are the cancellation odds of a rider? | Type 2 | This question is consumed by drivers within the app to evaluate the risk associated with accepting certain passengers. It is a service that improves the overall system experience by helping drivers avoid unreliable riders, increasing efficiency and fairness in ride allocation. |
| 5 | How many times has my app been accessed? | Type * | This question combines elements of user-facing insights and internal analytics, making it a mixed-purpose question. While it can be consumed by developers to understand engagement patterns, it can also be presented to users as feedback about their activity. Its impact lies in improving both system understanding and user awareness, though it does not directly enhance immediate decision-making like Type 2 questions. |
| 6 | How many users are actively using the map feature? | Type 4 | This question is consumed by developers or external stakeholders to understand how the map functionality is being used within the application. It is based on aggregated usage data, such as active users over time, and is typically visualized through dashboards like the one shown in the Maps analytics view. Its impact lies in supporting product decisions, feature prioritization, and potential optimization or monetization strategies, rather than directly improving the user experience in the moment. |




### Views 




BQ6
<img width="1000" height="397" alt="image" src="https://github.com/user-attachments/assets/ce3bd559-2350-45c7-8aea-7910e9599225" />



## 3. Eventual Connectivity
- escenarios (sin internet, timeout, etc.)
- comportamiento de la app
- Auth
- home (got que mande a sofi)
- lo que haga andres
- lo que hizo alejo

## 4. Local Storage Strategy
- qué guardan
- cómo
- por qué

## 5. Caching Strategy
- qué cachean
- cuándo
- por qué

## 6. Multi-threading Strategy
- dónde usan concurrencia
- por qué

## 7. Design Decisions / Rationale
- por qué eligieron esas estrategias

## 8. Ethics 

- Video