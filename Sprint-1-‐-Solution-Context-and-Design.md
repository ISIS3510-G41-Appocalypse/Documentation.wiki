# 1️⃣ Selected Application Overview
## 📌 Selected Problem
The current Wheels coordination system relies on WhatsApp group chats, where passengers and drivers manage rides through unstructured conversations. This generates uncertainty regarding availability, arrival times, pickup coordination, and payments. Passengers must scroll through multiple messages, wait for responses, and manually track confirmations, which increases the risk of delays, miscommunication, and last-minute cancellations. Additionally, there is no centralized system to monitor waiting times, driver reliability, or outstanding payments, making the process inefficient and difficult to manage.

## 💡 Proposed Solution
The proposed solution is a structured digital carpooling platform that replaces chat-based coordination with a reservation system. Users can browse available rides with open seats, select a pickup point, confirm instantly, and access predefined ride information such as departure time, route, vehicle details, and payment information. The platform integrates real-time GPS tracking, digital payments with balance control, cancellation penalties, and a rating system to promote accountability. This solution improves transparency, reduces uncertainty, and makes ride coordination more efficient and reliable.

## 💰 Revenue Model
(How the application will generate income)

## ⭐ Value Proposition
(Why the solution creates value and for whom)

---

# 2️⃣ Problems Alternative Solutions
| Problem | Alternative | Solution |
|----------|-------------|----------|
| Students currently coordinate rides through WhatsApp groups, leading to slow responses, repeated questions like “Do you have space?”, and uncertainty about availability. | Users send messages manually and wait for the driver to confirm seat availability. | A structured reservation system where only Wheels with available seats are displayed, allowing instant booking without back-and-forth messaging. |
| If all users interact in the same space without segmentation, ride visibility becomes disorganized and inefficient. | Everyone posts in the same chat group regardless of location. | A zone-based grouping system where users are organized by geographic areas to maintain order and system scalability. |
| Users waste time checking rides that are already full. | Drivers manually respond “No more seats” in chat. | The platform automatically hides Wheels without available capacity. |
| Students struggle to find rides that match their departure time, proximity, or trusted people. | They scroll through long chat histories to find relevant options. | An advanced filtering system that prioritizes departure time, closest location, friends or connected users, and driver rating to facilitate faster and more relevant ride selection. |
| Passengers often lack clear information about the driver, vehicle, route, and payment method before confirming. | They ask multiple follow-up questions manually. | A predefined ride information screen that displays departure time, driver rating, route, license plate, car details, and payment information before confirmation. |
| Passengers and drivers waste time deciding where exactly to meet. | They negotiate pickup points manually via chat. | The driver defines the route in advance, and passengers select their pickup point from predefined strategic stops along that route. |
| Drivers may not want certain users (e.g., low ratings) but lack structured decision control. | Drivers informally refuse in chat or accept unwillingly. | Drivers can pre-reserve seats for specific friends before publishing the Wheel and decline requests based on rating using predefined rejection messages. |
| Passengers do not know if the driver has actually left or if they are late. | They send messages asking “Are you coming?” | A real-time GPS tracking system is activated before departure, sending automatic notifications such as when the driver has left home, when a passenger is approaching the pickup point, when the passenger has arrived, and when the first pickup is completed. |
| Manual payment coordination creates friction and constant reminders like “Did you pay me?”. | Passengers transfer money separately using Nequi or similar apps and notify the driver manually. | An integrated digital payment system where the ride has a predefined fixed price, the amount to pay is automatically displayed, and the user only needs to click “Pay” and confirm. |
| Users may accumulate unpaid rides without consequences. | Drivers remind passengers individually. | A debt management system that displays who you owe and who owes you and blocks new ride requests until pending payments are completed. |
| Last-minute cancellations negatively impact both drivers and passengers. | No formal penalty exists; frustration accumulates. | A fine system applied when cancellations occur too close to departure time, ensuring accountability. |
| Users cannot reliably evaluate whether a driver or passenger is responsible and punctual. | Rely on informal reputation. | A post-ride rating system that evaluates punctuality, reliability, and behavior, including grade sanitization mechanisms to avoid abuse and maintain fairness. |

---

# 3️⃣ Context Canvas
<img alt="Clothing_Reuse_Brainstorming" src="https://github.com/user-attachments/assets/5f5d91bd-1ebc-4a32-bfbb-9267cf0baf18" style="max-width: 100%; height: auto;"/>

---

# 4️⃣ Persona Profiles
## 🚗 Driver Persona  
<img alt="Carpooling_Persona" src="https://github.com/user-attachments/assets/d62e5bfe-6e30-4ef6-8eb1-8d5155303c09" style="max-width: 100%; height: auto;"/>

## 🎓 Passenger Persona
<img alt="Clothing_Reuse_Persona" src="https://github.com/user-attachments/assets/21a323f3-7a64-4b84-8e42-a71dd0f92b0f" style="max-width: 100%; height: auto;"/>

---

# 5️⃣ Empathy Maps
## 🧩 Andrés Empathy Map
<img alt="Carpooling_Empathy_Map" src="https://github.com/user-attachments/assets/649d51a9-cb33-44dd-8703-6e38680271b9" style="max-width: 100%; height: auto;"/>

## 🧩 Gabriela Empathy Map
<img alt="Carpooling_Empathy_Map" src="https://github.com/user-attachments/assets/c385836c-feab-41bc-be9c-05592f64eec7" style="max-width: 100%; height: auto;"/>

---

# 6️⃣ Business Questions
| # | Question | Type | Justification |
|---|----------|------|--------------|
| 1 | Did we accomplish our goal of achieving an average loading time of 1000 ms for all features since our first MVP version was ready? | 1 | As developers, it is of interest to know if the first functional version of our app has a good quality related with giving a good excellent user experience in terms of waiting for responses. |
| 2 | Which part of the app’s code is causing the app to crash consistently? | 1 | As developers, it is important to identify the part of the app's code which is causing crash consistently to take decissions and improve the code in this part for improving the quality of the app solution. |
| 3 | What is the best option among all available Wheels to reach a destination in the least amount of time? | 2 | A user might be interested to know what is the best Wheels option in the least amount of time. So, the user can take a good decission to arrive early to his/her destination. |
| 4 | How many passengers have not yet paid for their trip? | 2 | A user (driver) might be interest to know and receives notifications about the passengers have not yet paid. So, the dirver has not to remember passengers and pressing them to pay. |
| 5 | What percentage of reservations have been canceled by a driver? | 2 | A user (rider) might be interest to know if another user (driver) is prone to cancel his trip at last second, so he can prioritize to take an offer from a more serious driver, so that he doesn't have to deal with last second logistics. |
| 6 | What percentage of reservations have been cancelled by a passenger? | 2 | A  user (driver) might be interested to know if another user (rider) is prone to cancel his trip at last second, so he can prioritize a slot in his car to a more serious rider, so that he doesn´t have to deal with last second logistics. |
| 7 | How long does a user take to complete a trip reservation on average? | 3 | This is taking into account that it is related to a certain feature into the application. Therefore, it is something concerning to the developer if it is actually being used |
| 8 | What are the routes most frequently used by drivers? | 5 (2,4) | A rider can find value and organize his personal logistics as he can expect rides on certain times and places. Also an advertiser can find value in knowing the transport habits of students to know at what times and what locations. |
| 9 | What is the profile of drivers who take the longest to pick up their passengers? | 2 | A user finds value in knowing punctuality habits form a driver so that wating times are reduced and logistics are betters. |
| 10 | What is the profile of drivers with the highest number of trips completed? | 4 | It is possible to sell this information to a car maintenance company, so it can offer its services and promotions at opportune times. |

---

# 7️⃣ Visualization Data Map
<img alt="Clothing_Reuse_Brainstorming" src="https://github.com/user-attachments/assets/130ab729-ecbd-46bb-ab36-4a7efb9caa3a" style="max-width: 100%; height: auto;"/>

---

# 8️⃣ Functional Scenarios
(Main user interactions and core system behaviors.)

---

# 9️⃣ Quality Scenarios
(Quality attributes with stimulus, response, and measurable criteria.)

---

# 🔟 User Interface Design Feedback
(Feedback collected on the UI design and proposed improvements.)