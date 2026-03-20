# 🧩 Sprint 2 – App Implementation

## 📄 Overview
Short paragraph explaining what we did in this sprint.

---

## 📊 1️⃣ Business Questions (BQs)

| # | Question | Type | Endpoint(s) Used | Rationale |
|---|----------|------|------------------|-----------|
| 4 | How many passengers have not yet paid for their trip? | Type 2 | GET /reservations, GET /payments | This question is supported by the reservations and payments endpoints. By retrieving all reservations and comparing them with existing payments (using reservation_id), the system can identify which reservations do not have an associated payment. This allows drivers to track pending payments and take action accordingly. |
| 5 | What percentage of reservations have been canceled by a driver? | Type 2 | GET /reservation_cancellations, GET /reservations | This question is supported by the reservation_cancellations endpoint. By filtering records where canceled_by = DRIVER and comparing them with the total number of reservations obtained from the reservations endpoint, the system can compute the percentage of cancellations caused by drivers. This provides useful insights for users when choosing reliable drivers. |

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


