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
### Funcionalidades
- Description
- Screenshots
- Important implementation details
### Business Questions (BQs)

| BQ | Type | Description |
|---|---|---|
| **BQ 1 — When are users scheduling their rides?** | **Type 4 — Descriptive analytics question** | This Business Question analyzes at what times users usually schedule rides. The collected scheduling timestamps help identify peak planning hours and mobility behavior patterns across the platform. |
| **BQ 2 — What is the percentage of cancellation for a driver?** | **Type 2 — Analytical question** | This Business Question evaluates driver cancellation behavior by calculating cancellation percentages using historical ride information. The results help identify reliability patterns and improve trust within the platform. |
| **BQ 3 — What is the rating of a rider?** | **Type 2 — Analytical question** | This Business Question allows users to evaluate rider reputation and reliability using historical ratings and ride feedback data. The application processes rating information collected after rides and calculates average scores per rider through rating statistics and ranking visualizations. |
| **BQ 4 — Which riders have not completed a trip recently, and how many days have passed since their last trip?** | **Type 2 — Direct user experience improvement** | This Business Question identifies riders who have not recently completed trips and calculates the number of days since their latest activity. The results can support personalized notifications, ride recommendations, and engagement strategies to improve user retention and platform activity. |


## Sprint 4 
### Funcionalidades
- Description
- Screenshots
- Important implementation details
### Business Questions (BQs)

---

# 4️⃣ Design Details and Strategies
*(Nota: Especificar las estrategias utilizadas en este sprint para cada una de las siguientes áreas)*

## Eventual connectivity strategy
- Descripción de la estrategia

## Local storage strategy
- Descripción de la estrategia

## Multi-threading strategy
- Descripción de la estrategia

## Caching strategy
- Descripción de la estrategia