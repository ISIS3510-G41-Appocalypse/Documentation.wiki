> [!NOTE]    
> It is important to clarify that in MS2, MS3, and MS4 the Wiki history shows changes primarily made by Juan Diego Rodríguez. This was due to a prior team agreement: all artifacts, descriptions, paragraphs, and documentation were collaboratively produced by the entire team and shared through our WhatsApp group, and Juan Diego consolidated and uploaded the final versions to the Wiki to maintain consistency in formatting and structure.  
>  
> However, this does **not** mean that the work was done individually. On the contrary, all deliverables were developed collaboratively and distributed equitably among team members. In this latest dfinal derivable sprint, we adjusted our workflow so that each team member uploaded the artifacts, descriptions, paragraphs, and documentation corresponding to their assigned tasks directly, ensuring clearer traceability of individual contributions.  
>  
> The equitable distribution of work can be clearly evidenced in our Kanban board, where all tasks were assigned and tracked per team member 
>  
> 🔗 [Sprint 1 - Kanban Bord](https://github.com/orgs/ISIS3510-G41-Appocalypse/projects/1)  
>  
> The board reflects task ownership, progress, and completion status, demonstrating that responsibilities were managed in a balanced and transparent manner throughout the sprint.

# 1️⃣ Selected Application Overview
## 📌 Selected Problem
The current Wheels coordination process relies on WhatsApp group chats, where drivers and passengers organize rides through informal message exchanges. Seat reservations are handled through repeated confirmations in the chat, which often leads to confusion when multiple users request spots simultaneously. Drivers must manually keep track of available seats, and passengers may feel unsure whether their reservation has been properly acknowledged, especially when responses overlap or arrive late.

Ride information is communicated across scattered messages, including departure time, route details, pickup points, and vehicle identification. As several conversations occur at the same time, users must search through long threads to gather the necessary details for a single trip. This increases the likelihood of misunderstandings and forces both drivers and passengers to repeatedly clarify logistical information.

Arrival coordination also becomes difficult when participants depend solely on text updates. Passengers may wait without precise knowledge of the driver’s location, while drivers attempt to confirm whether everyone has arrived at the meeting point before departure. These situations frequently affect punctuality and create tension during the pickup process.

Payment arrangements are completed through individual transfers that require manual confirmation. Drivers must verify each payment and address situations in which a passenger cancels at the last minute or fails to show up. In such cases, unused seats represent a direct cost for drivers, which can generate frustration and strain relationships between participants.

User reliability and behavior are informally perceived through personal experience rather than consistent evaluation. When delays, cancellations, or payment issues occur repeatedly, participants may lose confidence in the coordination process, making them hesitant to depend on it for regular transportation.

## 💡 Proposed Solution
The proposed solution consists of a structured digital platform designed to replace the current chat-based coordination model with an on-demand reservation system. Its primary objective is to allow users to browse available rides, select one that fits their schedule and location, and confirm their seat instantly without back-and-forth messaging. Only rides with available capacity are displayed, ensuring clarity and reducing uncertainty during the selection process.

Once a ride is selected, all relevant information is presented in a predefined and centralized format, including departure time, route, driver details, vehicle identification (such as license plate), and payment information. This structured presentation eliminates fragmented communication and enables users to make quick and informed decisions. Additionally, passengers can choose from designated pickup points aligned with the driver’s route, improving coordination and operational efficiency for both parties.

The platform integrates real-time GPS tracking for drivers and passengers, allowing users to monitor the vehicle’s location, estimated time of arrival, and ride status. This functionality enhances punctuality by improving synchronization at pickup points and reducing uncertainty during waiting times.

To address payment and accountability challenges, the system includes an integrated digital payment mechanism that automatically records transactions at the end of each ride. It also manages outstanding balances and applies penalties for last-minute cancellations or no-shows, ensuring fairness and reducing friction between participants.

Finally, a rating system enables users to evaluate both drivers and passengers based on punctuality, reliability, and overall behavior. This mechanism strengthens trust within the community and encourages responsible participation, transforming the coordination process into a more transparent, efficient, and dependable experience.

## 💰 Revenue Model
- **Native Advertisements:** The platform will generate income through non-invasive native advertisements that integrate organically within the interface. These placements will maintain a clean and seamless user experience while allowing brands to connect with users in a contextual and subtle way.

- **Data Monetization:** The platform will leverage aggregated and anonymized transportation behavior insights. This data can provide value to marketers targeting student and commuter segments, while maintaining user privacy and responsible data practices.

## ⭐ Value Proposition
We offer a seamless carpooling logistics experience that transforms chaotic group chat coordination into a smooth and structured process. Through clear ride selection, real-time tracking, and integrated payments, we remove confusion and reduce stress for both drivers and passengers.

For drivers, we simplify seat management and payment verification. For passengers, we provide clarity, punctuality, and confidence when booking and attending rides. Your ride, no stress.

---

# 2️⃣ Problems Alternative Solutions
| # | Problem | Alternative | Solution |
|---|----------|-------------|----------|
| 1 | Students currently coordinate rides through WhatsApp groups, leading to slow responses, repeated questions like “Do you have space?”, and uncertainty about availability. | Users send messages manually and wait for the driver to confirm seat availability. | A structured reservation system where only Wheels with available seats are displayed, allowing instant booking without back-and-forth messaging. |
| 2 | If all users interact in the same space without segmentation, ride visibility becomes disorganized and inefficient. | Everyone posts in the same chat group regardless of location. | A zone-based grouping system where users are organized by geographic areas to maintain order and system scalability. |
| 3 | Users waste time checking rides that are already full. | Drivers manually respond “No more seats” in chat. | The platform automatically hides Wheels without available capacity. |
| 4 | Students struggle to find rides that match their departure time, proximity, or trusted people. | They scroll through long chat histories to find relevant options. | An advanced filtering system that prioritizes departure time, closest location, friends or connected users, and driver rating to facilitate faster and more relevant ride selection. |
| 5 | Passengers often lack clear information about the driver, vehicle, route, and payment method before confirming. | They ask multiple follow-up questions manually. | A predefined ride information screen that displays departure time, driver rating, route, license plate, car details, and payment information before confirmation. |
| 6 | Passengers and drivers waste time deciding where exactly to meet. | They negotiate pickup points manually via chat. | The driver defines the route in advance, and passengers select their pickup point from predefined strategic stops along that route. |
| 7 | Drivers may not want certain users (e.g., low ratings) but lack structured decision control. | Drivers informally refuse in chat or accept unwillingly. | Drivers can pre-reserve seats for specific friends before publishing the Wheel and decline requests based on rating using predefined rejection messages. |
| 8 | Passengers do not know if the driver has actually left or if they are late. | They send messages asking “Are you coming?” | A real-time GPS tracking system is activated before departure, sending automatic notifications such as when the driver has left home, when a passenger is approaching the pickup point, when the passenger has arrived, and when the first pickup is completed. |
| 9 | Manual payment coordination creates friction and constant reminders like “Did you pay me?”. | Passengers transfer money separately using Nequi or similar apps and notify the driver manually. | An integrated digital payment system where the ride has a predefined fixed price, the amount to pay is automatically displayed, and the user only needs to click “Pay” and confirm. |
| 10 | Users may accumulate unpaid rides without consequences. | Drivers remind passengers individually. | A debt management system that displays who you owe and who owes you and blocks new ride requests until pending payments are completed. |
| 11 | Last-minute cancellations negatively impact both drivers and passengers. | No formal penalty exists; frustration accumulates. | A fine system applied when cancellations occur too close to departure time, ensuring accountability. |
| 12 | Users cannot reliably evaluate whether a driver or passenger is responsible and punctual. | Rely on informal reputation. | A post-ride rating system that evaluates punctuality, reliability, and behavior, including grade sanitization mechanisms to avoid abuse and maintain fairness. |

---

# 3️⃣ Context Canvas
<p align="center">
  <a href="https://github.com/user-attachments/assets/3ef25902-4afb-4e22-9cab-e5b25c28cf87" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/3ef25902-4afb-4e22-9cab-e5b25c28cf87" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

---

# 4️⃣ Persona Profiles
## 🚗 Driver Persona  
<p align="center">
  <a href="https://github.com/user-attachments/assets/d62e5bfe-6e30-4ef6-8eb1-8d5155303c09" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/d62e5bfe-6e30-4ef6-8eb1-8d5155303c09" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 🎓 Passenger Persona
<p align="center">
  <a href="https://github.com/user-attachments/assets/21a323f3-7a64-4b84-8e42-a71dd0f92b0f" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/21a323f3-7a64-4b84-8e42-a71dd0f92b0f" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 🧑‍💼 Group Administrator Persona
<p align="center">
  <a href="https://github.com/user-attachments/assets/0a5b3fe3-918d-4c5a-99c6-6aabb1968523" target="_blank">
    <img 
      alt="Administrator Persona" 
      src="https://github.com/user-attachments/assets/0a5b3fe3-918d-4c5a-99c6-6aabb1968523" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 💻 Developer Analytic Persona
<p align="center">
  <a href="https://github.com/user-attachments/assets/7e5b43d3-fdbc-48f3-8fbe-4409ba10b6d4" target="_blank">
    <img 
      alt="Administrative Persona" 
      src="https://github.com/user-attachments/assets/7e5b43d3-fdbc-48f3-8fbe-4409ba10b6d4" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

---

# 5️⃣ Empathy Maps
## 🧩 Andres Empathy Map
<p align="center">
  <a href="https://github.com/user-attachments/assets/9e111e38-3523-43e1-b021-60a7fb080003" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/9e111e38-3523-43e1-b021-60a7fb080003" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 🧩 Gabriela Empathy Map
<p align="center">
  <a href="https://github.com/user-attachments/assets/c385836c-feab-41bc-be9c-05592f64eec7" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/c385836c-feab-41bc-be9c-05592f64eec7" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 🧩 Martin Empathy Map
<p align="center">
  <a href="https://github.com/user-attachments/assets/13539eb3-d144-4da1-b234-b6ea9ae2906f" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/13539eb3-d144-4da1-b234-b6ea9ae2906f" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 🧩 Daniel Empathy Map
<p align="center">
  <a href="https://github.com/user-attachments/assets/07e5fb43-ec3e-4440-a918-2d1d680afb6b" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/07e5fb43-ec3e-4440-a918-2d1d680afb6b" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

---

# 6️⃣ Business Questions
| # | Question | Type | Justification |
|---|----------|------|--------------|
| 1 | Which part of the app’s code is causing the app to crash consistently? | 1 | As developers, it is important to identify the part of the app's code which is causing crash consistently to take decissions and improve the code in this part for improving the quality of the app solution. |
| 2 | Did we accomplish our goal of achieving an average loading time of 1000 ms for all features since our first MVP version was ready? | 1 | As developers, it is of interest to know if the first functional version of our app has a good quality related with giving a good excellent user experience in terms of waiting for responses. |
| 3 | What is the best option among all available Wheels to reach a destination in the least amount of time? | 2 | A user might be interested to know what is the best Wheels option in the least amount of time. So, the user can take a good decission to arrive early to his/her destination. |
| 4 | How many passengers have not yet paid for their trip? | 2 | A user (driver) might be interest to know and receives notifications about the passengers have not yet paid. So, the dirver has not to remember passengers and pressing them to pay. |
| 5 | What percentage of reservations have been canceled by a driver? | 2 | A user (rider) might be interest to know if another user (driver) is prone to cancel his trip at last second, so he can prioritize to take an offer from a more serious driver, so that he doesn't have to deal with last second logistics. |
| 6 | What percentage of reservations have been cancelled by a passenger?  | 2 | A  user (driver) might be interested to know if another user (rider) is prone to cancel his trip at last second, so he can prioritize a slot in his car to a more serious rider, so that he doesn´t have to deal with last second logistics. |
| 7 | What percentage of trips involve passengers using the feature to check the driver’s real-time location? | 3 | As developers, it is important to know whether a functionality considered critical is being used at the expected level. |
| 8 | How long does a user take to complete a trip reservation on average? | 3 | This is taking into account that it is related to a certain feature into the application. Therefore, it is something concerning to the developer if it is actually being used. |
| 9 | Which core features (route comparison, reliability indicator, payment tracking) are least used by users on percentage? | 3 | As developers, answering this business question will help determine whether features should be redesigned, promoted, or deprecated. |
| 10 | What percentage of users consult the driver reliability indicator before confirming a reservation? | 3 | As developers, it is important to know whether a functionality considered critical is being used at the expected level. |
| 11 | What is the profile of drivers with the highest number of trips completed?  | 4 | It is possible to sell this information to a car maintenance company, so it can offer its services and promotions at opportune times. |
| 12 | What is the time of day with the highest number of late trips? | 4 | As product owners, it is important to identify critical times of the day in order to make suggestions to users and prevent them from arriving late to their destinations. |
| 13 | What are the routes most frequently used by drivers?  | 5 (2,4) | A rider can find value and organize his personal logistics as he can expect rides on certain times and places. Also an advertiser can find value in knowing the transport habits of students to know at what times and what locations. |
| 14 | What is the profile of passengers with the most satisfactorily completed trips (no cancellations and timely payment)? | 5 (2,4) | A driver will be interested in knowing the profile of a good passenger who will not cancel the trip and will make timely payments. Furthermore, as product owners, it is important to identify good users (riders) in order to offer them promotions and build customer loyalty. |

---

# 7️⃣ Visualization Data Map
<p align="center">
  <a href="https://github.com/user-attachments/assets/3f62e37b-de56-45bb-97ec-0ff7d2578f8d" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/3f62e37b-de56-45bb-97ec-0ff7d2578f8d" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

---

# 8️⃣ Functional Scenarios
| # | Functional Scenario |
|---|---------------------|
| 1 | As a passenger, I want to open the app and browse a trip feed where the system automatically lists only rides that are currently active and still have seats available, updating the list as seats are taken or trips become unavailable, so that I can focus only on trips I can actually book and avoid wasting time evaluating options that are already full or no longer valid. |
| 2 | As a passenger, I want to select a trip from the feed and review a single structured trip view that consolidates all key information like departure time, full route, predefined pickup points along that route, driver identity, vehicle identification (including license plate), and the fixed price per seat, so that I can decide whether the trip fits my needs without sending messages to ask for missing details. |
| 3 | As a passenger, I want to request a seat on a specific trip and have the system validate that seats are still available, register my booking under that trip instance, assign me a reserved seat count, and immediately update the remaining capacity shown to other users, so that my reservation is confirmed instantly and I do not depend on delayed driver responses. |
| 4 | As a passenger, I want to choose my pickup point by selecting one of the predefined strategic stops the driver has aligned with their route, confirm that selection as part of my reservation, and have the system store it as my official meeting location for that trip, so that pickup coordination is standardized and both driver and passenger know exactly where to meet. |
| 5 | As a passenger, I want to follow the driver’s real-time GPS location as the trip approaches and during pickup, including seeing current position updates and an estimated arrival time to my selected pickup point, so that I can time my arrival accurately, reduce idle waiting, and avoid missing the driver due to uncertainty. |
| 6 | As a driver, I want to check a trip status view that shows each booked passenger’s selected pickup stop and whether they have arrived or are approaching, based on real-time location/status updates, so that I can decide when to depart, minimize delays, and confirm that passengers are ready at the correct meeting point. |
| 7 | As a passenger, I want to complete the ride payment through the platform at the end of the trip by confirming the fixed amount owed for my seat(s), executing the payment, and having the system automatically attach the transaction to that trip record, so that payment is seamless and I do not need to send separate transfer proofs or confirmations. |
| 8 | As a driver, I want the system to automatically reflect which passengers have paid for a completed trip, show any unpaid balances linked to specific users and trips, and update the trip’s financial status as payments are completed, so that I can close out rides without manually verifying individual transfers or tracking money across external apps. |
| 9 | As a passenger, I want to see a clear summary of any outstanding balances I owe from previous trips, understand which trip they belong to, and be temporarily blocked from booking new rides until I settle them through the platform, so that accountability is enforced consistently and drivers are protected from repeated non-payment. |
|10 | As a passenger, I want to cancel a booked ride and have the system determine whether the cancellation occurs within a restricted time window, automatically apply a predefined fine when applicable, and record the cancellation and fine in my account balance, so that cancellation rules are predictable and last-minute cancellations do not unfairly harm drivers. |
|11 | As a driver, I want to rate passengers after a completed ride by evaluating punctuality, reliability, and overall behavior for that trip instance, and have the system store the evaluation as part of the passenger’s aggregated reputation profile, so that future coordination is supported by trust signals and repeated problematic behavior is discouraged. |
|12 | As a passenger, I want to rate drivers after a completed ride based on punctuality, reliability, and overall behavior, and have the system apply fairness mechanisms (such as validation or sanitization) before updating the driver’s aggregated score, so that the reputation system remains credible and not driven by abusive or extreme ratings. |

---

# 9️⃣ Quality Scenarios
| # | Scenario Name | Quality Attributes | App Status and Context | Changes in the Context | System Reaction |
|---|---------------|-------------------|------------------------|------------------------|-----------------|
| 1 | Restricted access to institutional users. | Security. | The application login screen is active and the system is operating under normal conditions. | A user attempts to log into the application using an email address and password. | The system verifies that the email belongs to the "uniandes.edu.co" domain and validates the credentials. Access is granted only if both conditions are satisfied; otherwise, the login attempt is denied. |
| 2 | Simultaneous seat booking conflict. | Reliability. | The system is running during peak traffic hours with multiple users browsing and booking seats for the same ride. | Multiple users attempt to book the same seat at the same time. | The system processes the requests, prevents double reservations, and updates the seat availability so that the seat status is reflected to all users within 30 seconds. |
| 3 | Real-time driver tracking. | Performance. | An active trip is in progress, and the passenger is viewing the driver’s location on the map under normal network conditions. | The driver’s GPS location changes while driving toward the pickup or destination point. | The system updates the driver’s position on the passenger’s map so that the displayed location is no more than 2 seconds old. |
| 4 | Payment confirmation update. | Consistency, Data Integrity. | A passenger has completed a payment transaction and the payment provider has approved it. | The payment provider sends confirmation that the payment has been successfully processed. | The system updates the user’s order status to “Paid” within 5 minutes. |
| 5 | Payment provider outage. | Availability. | A user is attempting to complete a payment while the system is connected to an external payment provider. | The payment provider becomes unavailable during the transaction process. | The application detects the outage and displays a clear failure state to the user within 2 seconds of detecting the problem. |
| 6 | Lack of internet connection during the start of a trip. | Eventual connectivity, resilience. | A trip began, and the driver are consulting for the real time location of passengers. | The driver gets into a zone with poor internet connection and eventually the data connection is lost. | The app notifies the driver and the passengers about the driver’s poor internet connection and saves in local storage the previously agreed passenger location so that the driver can continue driving to the meeting point. |
| 7 | An app crash occurs while setting the meeting point. | Availability, resilience. | A user (rider) made a reservation and now he/she is available for setting the meeting point by choosing between the available options. | An app crash occurs while a rider tries to set the meeting point. The user selects the option to agree on the meeting point with the driver, but it does not work. Also, the trip will start soon. | The app sets a default meeting point, which is the nearest meeting point in route for the rider (user). |
| 8 | App crash before ending a trip and making payments. | Availability, resilience. | A trip is ending, and the riders want to make de payment for the trip. | An app crash occurs while a rider selects the option to make the trip payment. Additionally, other riders want to make the payment, but they are unable to do so. | The app saves payment-related information in local storage for each rider and for the driver. When the app is back up, it notifies riders that it is ready to process payments. In addition, the repair time is not counted toward fines for late payments. |
| 9 | Higher-than-normal number of riders using the app. | Performance, scalability, availability. | It is the afternoon of a study day. The Wheels offer is published in the app and updated with some new trips. | TransMilenio and bus stations are closed due to protests. As a result, many users access the app to make a reservation to use Wheels, as it is a good alternative to solve the problem. | The app scales dynamically and automatically without a manual configuration. In addition, riders have a limited time to make a reservation once they are in the app. |
| 10 | Proper flow in the seat selection interface. | Usability, performance. | A rider is finalizing a reservation by confirming a seat and setting the meeting point. | The user navigates rapidly between Wheels options, confirmation screens and setting meeting points screens. | The app’s interfaces transition smoothly, provides immediate visual feedback on selections for the user, and prevents duplicate confirmations. |
| 11 | Multilingual user interface support. | Internationalization, usability, accessibility. | An exchange student downloads the app to use it and find a good solution for going to the university. | When a foreign user installs the app, they change the app’s language setting from Spanish to English. | The app automatically adapts all interface components related to language, such as buttons, texts, dialogs, notifications, formats, and others, without requiring manual configuration. |
| 12 | Accessible ride confirmation. | Accessibility, usability, GUI Responsiveness. | The user is browsing available rides during peak hours (7:30 AM) on a mobile device outdoors. | The user has visual strain due to sunlight glare and needs to quickly confirm a ride before seats run out. | The system maintains high-contrast UI, scalable typography, screen-reader compatibility, and large tap targets so the ride can be confirmed without visual confusion or wrong selections. |

---

# 🔟 User Interface Design
<p align="center">
  <a href="https://github.com/user-attachments/assets/4948ab05-b975-4bdc-a7b3-aac233e3f3c4" target="_blank">
    <img 
      alt="Carpooling Persona" 
      src="https://github.com/user-attachments/assets/4948ab05-b975-4bdc-a7b3-aac233e3f3c4" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 💬 Feedback
As a team, we developed a prototype of our app’s interface with its core functionalities. To create the prototype, we used Google Stitch and Material Design (from Android) as the design system. We received feedback from our professor and two different groups. Below is a summary of the feedback received.
- The app’s name should be displayed on the home screen.
- The Wheels offers shown on the riders’ offer screen should be prioritized according to the nearest available Wheels for the user.
- While a rider is waiting to be picked up, the cancel trip button (with a reasonable cause) should use a color that encourages user action.
- Remove the create button (the button with the plus symbol) from the payment reporting screen shown to drivers after a trip ends.
- Remove the option to leave comments about a user as part of the post-trip review.
- Given the app’s target audience, it would be better to manage the rating system using visual tools such as icons or labels that indicate a user’s behavioral profile.
- When a trip begins, it would be a good idea to offer a button that integrates Waze into the app by calculating the route, mainly considering the start point, the end point, and the meeting points.
- A user should be able to appeal a rating after a trip.
- The home screen that shows the available Wheels should separate, using different colors, the options for trips to the university and trips from the university to other destinations.

# ⏸️ Ethical Reflection Component  
[Ethical Reflection Video](https://youtu.be/7dSyL2dMJeQ)
