# 🚗 ParkEazy

**ParkEazy** is a smart Android app built in **Android Studio** that helps users resolve parking conflicts and locate nearby parking spaces — making everyday parking simpler, faster, and stress-free.

---

## 🧠 Overview 

### 1️⃣ Blocked Car Notification
If your car (**Car A**) is blocked by another (**Car B**):

1. Open **ParkEazy**  
2. Scan the number plate of Car B  
3. The app checks its backend (Firebase + OneSignal DB) to identify the owner  
4. Instantly sends a **push notification** to the owner, requesting them to move their car  

No more searching for owners or calling security!

### 2️⃣ Nearby Parking Availability
Find open parking spots in real-time around your current location.  
The app shows **available spaces**, distance, and directions using integrated **Google Maps / Places APIs**.

---

## 🏗️ Tech Stack

- **Frontend:** Android Studio (Kotlin / Java)  
- **Backend:** Firebase (Auth + Realtime Database / Firestore + Cloud Functions)  
- **Push Notifications:** OneSignal + Firebase Cloud Messaging (FCM)  
- **OCR / Plate Scan:** Google ML Kit Text Recognition  
- **Maps:** Google Maps / Places API  

---

## ⚙️ Core Features

| Feature | Description |
|----------|--------------|
| 🔍 **Number Plate Scan** | Uses ML Kit OCR to detect the plate number from camera input |
| 📡 **Owner Lookup** | Queries Firebase DB to find the registered owner of that vehicle |
| 🔔 **Instant Notification** | Sends a push alert through OneSignal + Firebase asking them to move their car |
| 🗺️ **Nearby Parking Spots** | Displays available parking around the user with map view and distance |
| 🔐 **Authentication** | Secure sign-in and user ID linkage for cars and owners |
| 📊 **Logs / History** | Records past “nudge” or scan events for admin or security |

---

## 🧭 How It Works

```mermaid
flowchart LR
  A[User scans plate] --> B[OCR extracts text]
  B --> C[Firebase Function: lookupOwner]
  C --> D[(Firestore / Realtime DB)]
  D --> E[OneSignal push notification]
  E --> F[Owner's phone receives alert]
  A --> G[Nearby parking request] --> H[Maps API shows results]
