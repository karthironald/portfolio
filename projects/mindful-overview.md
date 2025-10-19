# Mindful (FinTrack)

**One-line summary:**  
A family-first personal finance app helping households manage itemized spending, recurring transactions, and personal inflation tracking.

---

## 🧩 Problem
Families track expenses in spreadsheets or generic apps, lacking item-level insights, inflation tracking, or shared accountability.

---

## 💡 Solution
- Native iOS app built with **SwiftUI** and backend powered by **Django REST Framework**.
- Models include:
  - `Transaction`, `TransactionItem`, `RecurringTransactions`, `LinkContribution`
- Core features:
  - Manual & recurring transactions
  - Expense itemization and bill upload
  - Budget alerting logic
  - Personal inflation insights
  - Entity-based tracking (for family members)

---

## ⚙️ Tech Stack
- **Frontend:** SwiftUI (MVVM architecture)
- **Backend:** Django REST Framework
- **Infra:** AWS EC2 + Nginx + Gunicorn + Celery + PostgreSQL
- **Storage:** S3 / Local (for receipt uploads)

---

## 🧠 My Role
- Designed and implemented all backend models and APIs
- Built iOS app UI/UX flows
- Implemented personal inflation and budget alert algorithms

---

## 🚀 Next Steps
- Add item mapping for price comparison between users
- Integrate multilingual item recognition for Indian regional variants
- Release v2 dashboard insights