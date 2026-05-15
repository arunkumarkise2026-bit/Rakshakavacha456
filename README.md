# 🛡️ Raksha-Kavach — Worker Safety Auditor
### MindMatrix VTU Internship Program | Project Title: 42
### Android App Development using GenAI — Healthcare/Industrial Safety

---

## 📱 App Overview

Raksha-Kavach is an Android Worker Safety Auditor app built in **Kotlin** using **Android Studio**. It helps construction and factory workers in small towns by:

- Selecting their daily task and getting a task-specific **Safety Gear Checklist**
- Visualizing **Risk Levels** with a Risk Meter
- Reporting **Near-Miss Incidents** (stored locally with Room DB)
- Taking a **Daily Safety Quiz** to build a culture of caution
- Earning a **Safety Score** for consecutive accident-free days
- Receiving **Start-of-Day push notifications** every morning at 8 AM

---

## 🎨 UI Design
- **High-visibility Yellow / Black** industrial color scheme
- Dark background (`#121212`) with golden yellow (`#FFD700`) accents
- Card-based Material Design UI
- Emoji-based avatars (no external 3D library needed — easily upgradable)

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | XML Layouts + ViewBinding |
| Navigation | Jetpack Navigation Component |
| Database | Room DB (Near-Miss logs + Safety Score) |
| Notifications | AlarmManager + BroadcastReceiver |
| Animations | Lottie (dependency included, ready to add .json files) |
| Charts | MPAndroidChart (dependency included) |

---

## 📂 Project Structure

```
app/src/main/java/com/rakshakavach/
├── ui/
│   ├── SplashActivity.kt          — Splash screen (2.5s)
│   ├── MainActivity.kt            — Bottom nav host
│   ├── home/
│   │   ├── HomeFragment.kt        — Task grid + Safety Score card
│   │   └── TaskAdapter.kt         — RecyclerView for task cards
│   ├── checklist/
│   │   ├── ChecklistFragment.kt   — Task-specific gear checklist
│   │   └── GearChecklistAdapter.kt
│   ├── riskmeter/
│   │   └── RiskMeterFragment.kt   — Risk meter + injury warnings
│   ├── incidentlog/
│   │   ├── IncidentLogFragment.kt — Near-miss report CRUD
│   │   └── IncidentAdapter.kt
│   └── quiz/
│       └── QuizFragment.kt        — 10-question daily safety quiz
├── data/
│   ├── model/Models.kt            — Task, SafetyGear, Incident, SafetyScore, QuizQuestion
│   ├── db/AppDatabase.kt          — Room DB + DAOs
│   └── repository/SafetyRepository.kt — All data operations
└── utils/
    └── NotificationHelper.kt      — Daily 8 AM safety reminders
```

---

## 🚀 How to Run

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer
- JDK 17
- Android SDK API 34
- Minimum device/emulator: Android 7.0 (API 24)

### Steps

1. **Open Android Studio** → `File` → `Open` → Select the `RakshaKavach` folder

2. **Wait for Gradle sync** to complete (it will download all dependencies automatically)

3. **Connect a device or start an emulator**

4. **Click Run ▶️** or press `Shift+F10`

### If Gradle Sync Fails:
- Go to `File` → `Project Structure` → ensure JDK is set to 17
- Go to `File` → `Settings` → `Build, Execution, Deployment` → `Gradle` → Use Gradle from: `wrapper`
- Click `File` → `Invalidate Caches / Restart`

---

## 📋 Features Implemented

### ✅ Task Selector
10 tasks: Welding, Height Work, Digging, Chemical Handling, Electrical, Construction, Painting, Heavy Lifting, Roofing, Machinery

### ✅ Safety Gear Checklist
Each task has a specific PPE list with checkboxes. "Mark Safe Day" awards +10 Safety Points.

### ✅ Risk Meter
Visual progress bar showing risk percentage (20%–100%) with color coding:
- 🟢 Green = Low Risk
- 🟡 Orange = Moderate Risk
- 🔴 Red = High/Extreme Risk

Includes "Without PPE" injury warning for each task.

### ✅ Safety Score System
- Persisted in Room DB
- Increases by 10 for each safe day marked
- Badge system: Getting Started → Safety Learner → Safety Pro → Safety Star → Safety Champion

### ✅ Incident Log (Near-Miss Reports)
- Room DB backed CRUD
- Report task, description, location, severity (LOW/MEDIUM/HIGH)
- Timestamp for each report
- Swipe/button to delete

### ✅ Daily Safety Quiz
- 10 real industrial safety questions
- Randomized each session
- Instant feedback with explanation
- Final score with badge

### ✅ Daily Push Notifications
- Scheduled at 8:00 AM every day via AlarmManager
- Persists across device reboots (BootReceiver)
- Randomized safety reminder messages

---

## 🔧 Customization Tips

### Adding Lottie Animations
1. Download `.json` files from [lottiefiles.com](https://lottiefiles.com) (search "helmet", "safety")
2. Place in `app/src/main/assets/`
3. Replace emoji TextViews with `LottieAnimationView` in XML

### Adding More Tasks
Edit `SafetyRepository.getAllTasks()` — add a new `Task(...)` object.

### Changing Notification Time
In `NotificationHelper.scheduleDailyReminder()`, change `HOUR_OF_DAY` value.

---

## 📊 Success Criteria (per project spec)

| Criteria | Status |
|---|---|
| Safety Checklist specific to task | ✅ |
| Start-of-Day safety reminder | ✅ |
| High-visibility Yellow/Black UI | ✅ |
| Risk Meter with injury visualization | ✅ |
| Near-Miss incident log (Room DB) | ✅ |
| Safety Score with consecutive days | ✅ |
| Daily Safety Quiz | ✅ |

---

*Built for MindMatrix VTU Internship Program — Project #42*
