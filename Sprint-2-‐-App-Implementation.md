# 🧩 Sprint 2 – App Implementation

## 📄 Overview
Short paragraph explaining what we did in this sprint.

---

## 📊 1️⃣ Business Questions (BQs)

| # | Question | Type | Endpoint Used | Rationale |
|---|----------|------|---------------|-----------|
| 4 | How many passengers have not yet paid for their trip? | Type 2 | GET /reservations, GET /payments | This is a Type 2 question because its answer is meant to be presented to the user inside the app and directly improve the driver's daily experience by showing pending payments. It is not telemetry for developers (Type 1), nor a feature adoption question (Type 3), nor a question aimed at third parties or business profit (Type 4). |
| 5 | What percentage of reservations have been canceled by a driver? | Type 2 | GET /reservation_cancellations, GET /reservations | This is a Type 2 question because its answer is intended to help riders make better decisions during normal app usage by informing them about driver reliability. The information is consumed by the end user in the interface, so it fits direct user experience improvement rather than telemetry, feature analysis, or third-party business value. |
| 6 | What percentage of reservations have been cancelled by a passenger? | Type 2 | GET /reservation_cancellations, GET /reservations | This is a Type 2 question because its answer is intended to help drivers in their day-to-day interaction with the app by showing rider reliability before accepting or prioritizing reservations. Since the answer is useful directly in the interface for the end user, it fits Type 2 instead of telemetry, feature analysis, or third-party data monetization. |
---

## ⚙️ 2️⃣ Implemented Functionalities

| # | Feature | Description | Related BQ |
|---|---------|-------------|------------|
|   |         |             |            |

---

## 📈 3️⃣ Analytics Pipeline

### Diagram
(put image here)

### Flow
App → Events → Backend → Storage → Analytics → BQ

---

## 🏗️ 4️⃣ Architecture

### Diagram
(put image here)

### Patterns
- MVVM
- Repository
- Navigation
- etc.

---

## 🧠 5️⃣ Rationale

Why this architecture and decisions?

---

## 🖥️ 6️⃣ Views (GUI)

| View | Purpose |
|------|--------|
|      |        |

---


