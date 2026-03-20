# 🧩 Sprint 2 – App Implementation

## 📄 Overview
Short paragraph explaining what we did in this sprint.

---

## 📊 1️⃣ Business Questions (BQs)

| # | Question | Type | Endpoint Used | Rationale |
|---|----------|------|------------------|-----------|
| 4 | How many passengers have not yet paid for their trip? | Type 2 | GET /reservations, GET /payments | This is a Type 2 question because it requires combining two datasets (reservations and payments) and performing a comparison to identify missing relationships (reservations without payments). It is not a simple lookup (Type 1) since it involves cross-referencing and counting results. |
| 5 | What percentage of reservations have been canceled by a driver? | Type 2 | GET /reservation_cancellations, GET /reservations | This is a Type 2 question because it requires filtering (canceled_by = DRIVER) and computing a percentage over a total (all reservations). It involves aggregation and comparison, not just retrieving data, which goes beyond Type 1. |
| 6 | What percentage of reservations have been cancelled by a passenger? | Type 2 | GET /reservation_cancellations, GET /reservations | This is a Type 2 question because it requires filtering (canceled_by = RIDER) and calculating a ratio relative to total reservations. The need for aggregation and percentage computation makes it more complex than a simple query (Type 1). |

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


