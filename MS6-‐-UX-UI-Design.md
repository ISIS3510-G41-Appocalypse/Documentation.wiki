# 1️⃣ Value Proposition
We offer a seamless carpooling logistics experience that transforms chaotic group chat coordination into a smooth and structured process. Through clear ride selection, real-time tracking, and integrated payments, we remove confusion and reduce stress for both drivers and passengers.

For drivers, we simplify seat management and payment verification. For passengers, we provide clarity, punctuality, and confidence when booking and attending rides. Your ride, no stress.

---

# 2️⃣ UX/UI Design
## 🎨 Colour Palette
While carpooling is an act of exploration and community-building, it requires a foundation of trust and safety. We want people to feel comfortable navigating places and meeting people with ease. We want them to feel taken care of and trust their accounting is safe in our hands. That is why we have chosen the following.

| Role | Color name | Hex code | Mood |
|------|------------|----------|------|
| Primary | Prussian Blue | #0F172A | Deep, dark sea. It represents navigation, confidence, and the app's "anchor". |
| Secondary | Dark Cyan | #0D9488 | The color of shallow water. Used for "Active Rides" and "Payments Made". It is meant to evoke tranquility and comfort. |
| Neutral | Bright Snow | #F8FAFC | Our  main background color to keep things "Stress-Free". It is supposed to bring peace and ease. |
| Accent | Autumn Ember | #B45309 | A rich, muted, orangey brown. It feels almost metallic yet grounded, allowing users to perceive our financial services as prosperous but still grounded. |
| Detail | Cool Steel | #94A3B8 | Fog on the water. Used for secondary text and borders. To accentuate details in an not aggressive way. |

<p align="center">
  <a href="https://github.com/user-attachments/assets/a1921f9a-8415-4e08-ae10-7c63ff9db745" target="_blank">
    <img 
      alt="ColourPalette" 
      src="https://github.com/user-attachments/assets/a1921f9a-8415-4e08-ae10-7c63ff9db745" 
      style="max-width: 100%; height: auto;"
    />
  </a>
</p>
<p align="center"><em>Click on the image to view it in full size.</em></p>

## 🔤 Fonts
- **Heading Font:** Lexend. This font was scientifically designed to reduce visual stress and improve reading speed.It looks friendly and safe. 
- **Body font:**  Space grotesk. It is sharp and feels like a pilots manual. It works to give clarity and ease to technical aspects such as logistics and financial services. <br>

As a bundle, this pairing creates a Human - logistics hybrid. We get a readability and safety feeling from the Lexend, with a precise and data driven logistics feel with the Sapace Grotesk. 
Now, for each font chosen, we present use cases in components of our UI design.

| Use case | Font choice | Why? |
|----------|-------------|------|
| Main Headers | Lexend (Bold) | It feels incredibly friendly and "safe". The rounded shapes reduce anxiety and give a welcoming vibe, supporting what is stated in the value proposition. |
| Financial Data | Space Grotesk (Medium) | The numbers in Space Grotesk look technical and professional. It gives users confidence that the "Bookkeeping" is reliable. |
| Buttons/Actions | Lexend (Medium) | Lexend is designed for quick scanning, helping users make fast decisions without stress. |
| Map/Ride Details | Space Grotesk (Regular) | The slightly boxy geometric feel of this font mimics GPS coordinates and technical logs perfect for the "Explorer" side. |

## 🖼️ Icons and Images
As part of the UX/UI design, we chose to use icons with a basic style. Likewise, we opted for 2D vector images to convey a friendly tone, similar to Senecare, when explaining each interaction or piece of information. To illustrate this design decision, we present icons and images in the chosen style. These icons and images were generated with Stitch, so the screens shown are not the final version of our UI design; they only illustrate the icons and images intended to be used in the app.
<p align="center">
<img style="max-width: 100%; height: auto;" alt="screen1" src="https://github.com/user-attachments/assets/04ff590b-a6f3-4899-9eec-caead8ce9fdf" />
<img style="max-width: 100%; height: auto;" alt="screen2" src="https://github.com/user-attachments/assets/379476cc-4408-4a40-a132-06d4db12cb81" />
<img style="max-width: 100%; height: auto;" alt="screen3" src="https://github.com/user-attachments/assets/1ddd053d-6b99-4e3c-a535-75f81bceb20a" />
<img style="max-width: 100%; height: auto;" alt="screen4" src="https://github.com/user-attachments/assets/b8a427d1-6a2a-4d8e-9f7b-1f3a29c9d950" />
</p>

## 📱 UI Prototype
### 🧑‍🦱 Rider Role

### 🚘 Driver Role


## 🗺️ Navigational Patterns
### 🧑‍🦱 Rider
- The home screen for the passenger will be the window that displays the available ride offers. This screen will have a permanent filter indicating which rides are heading to the university and which rides are from the university. Similarly, the order in which rides are displayed must be prioritized based on the proximity of the ride’s starting point to the passenger’s location. In addition, the passenger can filter rides by zone, price, or available seats.
- Once the passenger selects a ride using the “Book” button, the ride is added to their list of rides for management. There, they can open the ride to cancel it, view detailed information about the driver, or start a chat with the driver.
- After the ride begins, the passenger can open the ride to check the driver’s real‑time location. Within this option, the passenger may cancel the ride if they see that the driver is going to miss the scheduled pick‑up time or location.
- If the ride is completed successfully, the passenger must have an enabled button within the ride window to pay for the ride and finalize it.
- Whether the ride was canceled or completed successfully, the passenger must be able to rate the driver (using a rating score and representative tags).
### 🚘 Driver 
- The driver’s home screen is the window that displays the rides they have completed, where they also have the option to create a new ride.
- When selecting the option to create a new ride, a screen is displayed where the driver can adjust the price, departure time, and the route they will take. They can also reserve seats for friends or acquaintances.
- Within their list of rides, the driver can apply filters for pending, in‑progress, or completed rides.
- For pending rides, the driver can access and review information about passengers who have reserved a seat. There, the driver can decide whether to accept or reject a passenger’s reservation. This is also where the driver goes to start a ride.
- For in‑progress rides, the driver can access the real‑time location of passengers. Likewise, they can tap a button to integrate their scheduled route with Waze, allowing them to follow the lowest‑cost route that accounts for the origin, destination, and passenger pickup points.
- For completed rides, the driver can review the payment summary to determine which passengers have paid and which have not.
- Once a ride is completed, the driver must be able to rate each passenger using a rating score and representative tags.