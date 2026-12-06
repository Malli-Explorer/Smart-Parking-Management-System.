# Smart Parking Management System (SPM)

**Web + IoT + Digital Payments** — An end-to-end connected parking management platform for a 20-bay (5×4, `A1`–`D5`) facility supporting **2-Wheeler (`2W`)**, **4-Wheeler (`4W`)**, and **EV Charging (`EV`)** zones.

## Live Prototype
- [Smart Parking Management System Prototype (Google Sites)](https://sites.google.com/u/0/d/11o6J_BetssOjm2Iuy4NTxnD862on_kGt/preview)

## Repository Contents
- `FINALIZEDDOC.docx` — PBL Project Documentation (Report)
- `pptsmp.pptx` — Project Presentation (PPT)
- `codesnippets.md` — Source Code Snippets (MySQL Schema, Frontend JS/Tailwind, Django Backend & ESP32 IoT Firmware)

## Key Features
- **1-Scan Entrance QR Onboarding:** Auto-fills driver details (`Driver ID`, `Name`, `Phone Number`) and captures vehicle registration & type.
- **Live 5×4 (20-Bay) Grid:** Real-time `VACANT` / `OCCUPIED` visibility filtered by `2W` (Row A), `4W` (Rows B–C), and `EV` (Row D).
- **Ultrasonic Bay Sensor Verification:** Confirms physical bay occupancy and triggers a wrong-slot alert with a **1-tap slot switch**.
- **10-Minute Slab Billing:** Automated duration metering (`₹5 / 10 min` for `2W`/`4W`, `₹6 / 10 min` for `EV`, minimum 1 slab).
- **UPI Checkout & Mobile Exit QR Pass:** Optical QR gate verification opens the boom barrier on `PAID` passes or locks the gate with inline UPI pay on overstay.
- **Attendant Fallback & Offline Sync:** Manual 20-slot override grid, walk-in vehicle logging, and local offline queue with automatic cloud sync.

## Technology Stack
- **Frontend:** HTML5, CSS3, JavaScript (ES6+), Tailwind CSS
- **Backend:** Python Django / Node.js
- **Database:** MySQL (`Drivers`, `Parking_Slots`, `Parking_Sessions`, `Payments_QR_Passes`, `Attendant_Logs`)
- **Integrations:** UPI Payment Gateway API, Ultrasonic Bay Sensors, Optical QR Scanner, Boom Barrier Controller
