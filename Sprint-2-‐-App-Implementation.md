# 🧩 Sprint 2 – App Implementation

## 📄 Overview
Short paragraph explaining what we did in this sprint.

---

## 📊 1️⃣ Business Questions (BQs)

| # | Question | Type | Rationale |
|---|----------|------|-----------|
| 4 | How many passengers have not yet paid for their trip? | Type 2 | This question can be answered using reservation and payment data from the backend. By comparing existing reservations against registered payments, the system can identify which riders still have pending payments. This provides direct value to drivers, since it helps them track unpaid trips without relying on memory or manual follow-up. |
| 5 | What percentage of reservations have been canceled by a driver? | Type 2 | This question can be answered using the reservation_cancellations data. By filtering cancellations where canceled_by = DRIVER and comparing them against the total number of reservations, the system can compute the percentage of cancellations caused by drivers. This helps riders identify unreliable drivers and make better decisions when selecting a trip that is why is a service that can be consumed by users.  |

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


