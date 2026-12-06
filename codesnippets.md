CREATE DATABASE IF NOT EXISTS smart_parking_spm;
USE smart_parking_spm;

-- 1. Drivers Table
CREATE TABLE Drivers (
    driver_id VARCHAR(36) PRIMARY KEY,
    driver_name VARCHAR(100) NOT NULL,
    phone_number VARCHAR(20) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. Parking_Slots Table (20 Bays: A1-D5)
CREATE TABLE Parking_Slots (
    slot_id VARCHAR(10) PRIMARY KEY,
    row_zone CHAR(1) NOT NULL,
    vehicle_type ENUM('2W', '4W', 'EV') NOT NULL,
    status ENUM('VACANT', 'OCCUPIED') NOT NULL DEFAULT 'VACANT',
    current_vehicle VARCHAR(20) NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 3. Parking_Sessions Table
CREATE TABLE Parking_Sessions (
    session_id VARCHAR(36) PRIMARY KEY,
    driver_id VARCHAR(36) NOT NULL,
    slot_id VARCHAR(10) NOT NULL,
    vehicle_no VARCHAR(20) NOT NULL,
    vehicle_type ENUM('2W', '4W', 'EV') NOT NULL,
    entry_time DATETIME NOT NULL,
    exit_time DATETIME NULL,
    duration_mins INT DEFAULT 0,
    sensor_verified BOOLEAN DEFAULT FALSE,
    status ENUM('RESERVED', 'PARKED', 'COMPLETED') NOT NULL DEFAULT 'RESERVED',
    FOREIGN KEY (driver_id) REFERENCES Drivers(driver_id),
    FOREIGN KEY (slot_id) REFERENCES Parking_Slots(slot_id)
);

-- 4. Payments_QR_Passes Table
CREATE TABLE Payments_QR_Passes (
    pass_id VARCHAR(36) PRIMARY KEY,
    session_id VARCHAR(36) NOT NULL,
    upi_txn_id VARCHAR(64) NULL,
    amount_paid DECIMAL(8,2) NOT NULL DEFAULT 0.00,
    balance_due DECIMAL(8,2) NOT NULL DEFAULT 0.00,
    qr_payload VARCHAR(255) NOT NULL,
    qr_status ENUM('PENDING', 'PAID', 'PAYMENT_REQUIRED', 'USED') NOT NULL DEFAULT 'PENDING',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (session_id) REFERENCES Parking_Sessions(session_id)
);

-- 5. Attendant_Logs & Slot_Change_Logs
CREATE TABLE Attendant_Logs (
    log_id VARCHAR(36) PRIMARY KEY,
    slot_id VARCHAR(10) NOT NULL,
    vehicle_no VARCHAR(20) NULL,
    action ENUM('MANUAL_OCCUPIED', 'MANUAL_VACANT', 'WALK_IN_ENTRY') NOT NULL,
    sync_status ENUM('SYNCED', 'QUEUED_OFFLINE') NOT NULL DEFAULT 'SYNCED',
    timestamp DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (slot_id) REFERENCES Parking_Slots(slot_id)
);

CREATE TABLE Slot_Change_Logs (
    change_id VARCHAR(36) PRIMARY KEY,
    session_id VARCHAR(36) NOT NULL,
    previous_slot_id VARCHAR(10) NOT NULL,
    new_slot_id VARCHAR(10) NOT NULL,
    reason VARCHAR(120) NOT NULL,
    timestamp DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (session_id) REFERENCES Parking_Sessions(session_id)
);

-- Seed 20 Bays (Row A: 2W, Rows B-C: 4W, Row D: EV)
INSERT INTO Parking_Slots (slot_id, row_zone, vehicle_type, status) VALUES
('A1','A','2W','VACANT'),('A2','A','2W','VACANT'),('A3','A','2W','VACANT'),('A4','A','2W','VACANT'),('A5','A','2W','VACANT'),
('B1','B','4W','VACANT'),('B2','B','4W','VACANT'),('B3','B','4W','VACANT'),('B4','B','4W','VACANT'),('B5','B','4W','VACANT'),
('C1','C','4W','VACANT'),('C2','C','4W','VACANT'),('C3','C','4W','VACANT'),('C4','C','4W','VACANT'),('C5','C','4W','VACANT'),
('D1','D','EV','VACANT'),('D2','D','EV','VACANT'),('D3','D','EV','VACANT'),('D4','D','EV','VACANT'),('D5','D','EV','VACANT');
const SLAB_RATES = { "2W": 5, "4W": 5, "EV": 6 };

const state = {
  driver: { id: "DRV-101", name: "Mallikarjuna K.", phone: "+91 98480 24680" },
  vehicleNo: "AP 07 DQ 4512",
  vehicleType: "4W",
  selectedSlot: null,
  elapsedMinutes: 0,
  paidAmount: 0,
  slots: [
    { id: "A1", type: "2W", status: "VACANT", vehicle: null },
    { id: "A2", type: "2W", status: "OCCUPIED", vehicle: "AP 07 BK 1120" },
    { id: "A3", type: "2W", status: "VACANT", vehicle: null },
    { id: "A4", type: "2W", status: "OCCUPIED", vehicle: "TS 09 EF 8821" },
    { id: "A5", type: "2W", status: "VACANT", vehicle: null },
    { id: "B1", type: "4W", status: "OCCUPIED", vehicle: "AP 39 CC 9012" },
    { id: "B2", type: "4W", status: "OCCUPIED", vehicle: "TN 01 AB 3421" },
    { id: "B3", type: "4W", status: "VACANT", vehicle: null },
    { id: "B4", type: "4W", status: "VACANT", vehicle: null },
    { id: "B5", type: "4W", status: "OCCUPIED", vehicle: "AP 16 DX 7744" },
    { id: "C1", type: "4W", status: "VACANT", vehicle: null },
    { id: "C2", type: "4W", status: "VACANT", vehicle: null },
    { id: "C3", type: "4W", status: "OCCUPIED", vehicle: "KA 05 MN 5190" },
    { id: "C4", type: "4W", status: "VACANT", vehicle: null },
    { id: "C5", type: "4W", status: "VACANT", vehicle: null },
    { id: "D1", type: "EV", status: "VACANT", vehicle: null },
    { id: "D2", type: "EV", status: "OCCUPIED", vehicle: "AP 39 EV 0099" },
    { id: "D3", type: "EV", status: "VACANT", vehicle: null },
    { id: "D4", type: "EV", status: "VACANT", vehicle: null },
    { id: "D5", type: "EV", status: "OCCUPIED", vehicle: "AP 28 GH 6011" }
  ]
};

function renderParkingGrid(containerId) {
  const grid = document.getElementById(containerId);
  grid.innerHTML = state.slots.map(slot => {
    const isMatch = slot.type === state.vehicleType && slot.status === "VACANT";
    const badgeClass = slot.status === "VACANT"
      ? (isMatch ? "border-emerald-500 bg-emerald-50" : "border-slate-200 bg-white opacity-70")
      : "border-rose-300 bg-rose-50";

    return `
      <button onclick="selectSlot('${slot.id}')"
        ${slot.status === "OCCUPIED" ? "disabled" : ""}
        class="p-3 rounded-xl border text-left transition ${badgeClass}">
        <div class="flex justify-between items-center">
          <span class="font-bold text-slate-800">${slot.id} <small class="text-slate-500">(${slot.type})</small></span>
          <span class="text-xs font-semibold px-2 py-0.5 rounded ${
            slot.status === "VACANT" ? "bg-emerald-600 text-white" : "bg-rose-600 text-white"
          }">${slot.status}</span>
        </div>
        <p class="text-xs text-slate-500 mt-2">${slot.vehicle || "Empty Bay"}</p>
      </button>`;
  }).join("");
}

function verifyBaySensor(detectedSlotId) {
  if (detectedSlotId === state.selectedSlot) {
    return { verified: true, message: `Sensor Verified: Parked in ${detectedSlotId}` };
  }
  return {
    verified: false,
    alert: `Wrong Slot Detected! Sensor detected vehicle in bay ${detectedSlotId} instead of ${state.selectedSlot}.`,
    switchAction: () => switchBookingSlot(detectedSlotId)
  };
}

function switchBookingSlot(newSlotId) {
  const prevSlot = state.slots.find(s => s.id === state.selectedSlot);
  const nextSlot = state.slots.find(s => s.id === newSlotId);
  if (prevSlot) { prevSlot.status = "VACANT"; prevSlot.vehicle = null; }
  if (nextSlot) { nextSlot.status = "OCCUPIED"; nextSlot.vehicle = state.vehicleNo; }
  state.selectedSlot = newSlotId;
}

function calculateSlabFare(elapsedMins, slotType) {
  const slabs = Math.max(1, Math.ceil(elapsedMins / 10));
  const rate = SLAB_RATES[slotType] ?? 5;
  return { slabs, rate, totalFare: slabs * rate };
}
const OFFLINE_QUEUE_KEY = "spm_attendant_offline_queue";

async function logAttendantAction(slotId, vehicleNo, action) {
  const record = {
    log_id: crypto.randomUUID(),
    slot_id: slotId,
    vehicle_no: vehicleNo || null,
    action,
    timestamp: new Date().toISOString()
  };

  if (!navigator.onLine) {
    const queue = JSON.parse(localStorage.getItem(OFFLINE_QUEUE_KEY) || "[]");
    queue.push({ ...record, sync_status: "QUEUED_OFFLINE" });
    localStorage.setItem(OFFLINE_QUEUE_KEY, JSON.stringify(queue));
    return { synced: false, queuedCount: queue.length };
  }

  const res = await fetch("/api/attendant/override", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(record)
  });
  return res.json();
}

window.addEventListener("online", async () => {
  const queue = JSON.parse(localStorage.getItem(OFFLINE_QUEUE_KEY) || "[]");
  if (queue.length === 0) return;

  const res = await fetch("/api/attendant/sync", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ records: queue })
  });

  if (res.ok) {
    localStorage.removeItem(OFFLINE_QUEUE_KEY);
    console.info(`Synced ${queue.length} offline attendant record(s) to cloud.`);
  }
});
#include <WiFi.h>
#include <HTTPClient.h>

const int TRIG_PIN = 5, ECHO_PIN = 18, BARRIER_RELAY_PIN = 23;
const char* SLOT_ID = "B3";
const char* API_SENSOR_URL = "https://spm.example.com/api/sensors/verify";
bool lastOccupied = false;

long readDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  return duration * 0.034 / 2;
}

void loop() {
  long distCm = readDistanceCm();
  bool isOccupied = (distCm > 2 && distCm < 120);

  if (isOccupied != lastOccupied && WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    http.begin(API_SENSOR_URL);
    http.addHeader("Content-Type", "application/json");
    String body = String("{\"slot_id\":\"") + SLOT_ID + "\",\"occupied\":" + (isOccupied ? "true" : "false") + "}";
    http.POST(body);
    http.end();
    lastOccupied = isOccupied;
  }
  delay(1500);
}
