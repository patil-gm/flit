# FLIT App Documentation Pack (React Native + Firebase)

This folder contains developer-oriented, technical documentation for the **FLIT** calorie & fitness tracker app tailored for Indian users. All files are in Markdown (`.md`) format, ready for GitHub or direct developer handoff.

---

## Folder Structure

```
/FLIT_docs
│
├── 01_PRODUCT_REQUIREMENTS_DOCUMENT.md
├── 02_SOFTWARE_REQUIREMENTS_SPECIFICATION.md
├── 03_SYSTEM_ARCHITECTURE.md
├── 04_API_DOCUMENTATION.md
├── 05_DATABASE_DESIGN.md
├── 06_UI_UX_DESIGN_GUIDE.md
├── 07_USER_FLOW.md
├── 08_PROJECT_ROADMAP.md
├── 09_LEGAL_AND_COMPLIANCE.md
└── 10_DEPLOYMENT_AND_MAINTENANCE.md
```

---

## 01_PRODUCT_REQUIREMENTS_DOCUMENT.md

### App Name: FLIT
### Tagline: Track your calories, meals & workouts — the Indian way.

**Goals:**
- Track daily calorie intake, steps, and workouts.
- Comprehensive Indian cuisine database (breakfast, lunch, dinner, snacks, desserts).
- Personalized recommendations based on fitness goals.

**Target Audience:**
- Age 18–45, urban/semi-urban India
- Health-conscious, fitness enthusiasts, beginners

**Key Features:**
1. User Profile (gender, age, height, weight, activity level, dietary preference)
2. Calorie Tracker with Indian food database
3. Meal Logging (manual, voice input, barcode scan)
4. Workout Tracker (manual and API integration with Google Fit / Apple Health)
5. Step Counter
6. Progress Dashboard (daily/weekly/monthly stats)
7. Notifications & Reminders
8. Cloud Sync & Offline Mode

**Success Metrics:**
- 50K active users in 6 months
- Daily engagement ≥ 60%
- 2,000+ Indian food items in database

---

## 02_SOFTWARE_REQUIREMENTS_SPECIFICATION.md

### Functional Requirements
| ID | Feature | Description |
|----|--------|-------------|
| FR1 | User Auth | Email, phone, Google/Facebook sign-in (Firebase Auth) |
| FR2 | Profile | Collects age, gender, height, weight, goal |
| FR3 | Food DB | Calorie, protein, carbs, fat for Indian foods |
| FR4 | Meal Logging | Add meal manually or voice; barcode support |
| FR5 | Workout Logging | Manual input or fitness API integration |
| FR6 | Step Counter | Use phone sensors or API integration |
| FR7 | Dashboard | Show calories in/out, steps, workouts in graphs |
| FR8 | Notifications | Meal, hydration, workout reminders |
| FR9 | Cloud Sync | Firestore sync across devices |
| FR10 | Offline Mode | Local caching with Firestore offline support |

### Non-Functional Requirements
- **Performance:** App load <2s, API <500ms
- **Scalability:** 100K concurrent users
- **Security:** OAuth 2.0, Firebase Security Rules, HTTPS, encryption
- **Compatibility:** Android 10+, iOS 14+
- **Availability:** 99.9% uptime

---

## 03_SYSTEM_ARCHITECTURE.md

### Architecture
**Type:** Client–Server (React Native app + Firebase backend)

**Components:**
- Frontend: React Native (Expo or bare workflow)
- Backend: Firebase Functions
- Database: Firestore
- Storage: Firebase Storage
- Authentication: Firebase Auth
- Analytics: Firebase Analytics / Crashlytics
- Notifications: Firebase Cloud Messaging

**Diagram:**
```
User App (React Native) --> Firebase Auth --> Firestore --> Cloud Functions --> Analytics
          |--> FCM --> Notifications
          |--> Storage --> Images / Media
```

**Integrations:**
- Google Fit / Apple HealthKit
- Payment Gateway (Stripe / Razorpay for premium)
- Barcode scanner SDK (for packaged foods)

---

## 04_API_DOCUMENTATION.md

**Base URL:** `https://api.flitapp.com/v1/`

| Endpoint | Method | Description | Auth |
|----------|--------|-------------|------|
| /auth/signup | POST | Create user | ❌ |
| /auth/login | POST | Login user | ❌ |
| /user/profile | GET | Get profile | ✅ |
| /user/profile | PUT | Update profile | ✅ |
| /food/search | GET | Search Indian foods | ✅ |
| /meal/log | POST | Add meal | ✅ |
| /meal/list | GET | List meals by date | ✅ |
| /workout/log | POST | Add workout | ✅ |
| /stats/summary | GET | Daily/weekly stats | ✅ |

**Example Request:**
```json
POST /meal/log
{
  "userId": "abc123",
  "foodId": "paneer_butter_masala",
  "quantity": 200,
  "date": "2026-01-10"
}
```

**Example Response:**
```json
{
  "success": true,
  "caloriesAdded": 385,
  "macros": {"protein": 16, "carbs": 14, "fats": 28}
}
```

---

## 05_DATABASE_DESIGN.md

**Firestore Collections & Sample Documents:**

### users
```json
{
  "id": "abc123",
  "name": "Rahul",
  "email": "rahul@example.com",
  "age": 28,
  "gender": "male",
  "height": 175,
  "weight": 70,
  "goal": "lose"
}
```

### foods
```json
{
  "id": "paneer_butter_masala",
  "name": "Paneer Butter Masala",
  "category": "main_course",
  "calories": 385,
  "protein": 16,
  "carbs": 14,
  "fats": 28
}
```

### meals
```json
{
  "id": "meal001",
  "userId": "abc123",
  "foodId": "paneer_butter_masala",
  "quantity": 200,
  "date": "2026-01-10"
}
```

### workouts
```json
{
  "id": "workout001",
  "userId": "abc123",
  "type": "yoga",
  "duration": 45,
  "caloriesBurned": 150,
  "date": "2026-01-10"
}
```

### steps
```json
{
  "id": "step001",
  "userId": "abc123",
  "stepCount": 8500,
  "date": "2026-01-10"
}
```

---

## 06_UI_UX_DESIGN_GUIDE.md

**Screens:**
1. Onboarding / Profile Setup
2. Dashboard (Calories, Steps, Workouts)
3. Meal Logging
4. Workout Logging
5. Progress Charts
6. Notifications & Reminders
7. Settings / Profile

**Design Guidelines:**
- Colors: Green (#2ECC71), Orange (#E67E22), White (#FFFFFF)
- Typography: Poppins / Inter
- Icons: Feather / Material

**Figma File Reference:** `FLIT_UI_V1.fig` (screens: onboarding, dashboard, meal log, workout log, progress charts)

---

## 07_USER_FLOW.md

```
Start --> Login/Signup --> Profile Setup --> Dashboard
  |--> Add Meal --> Search / Voice / Barcode --> Save
  |--> Add Workout --> Select Type --> Save
  |--> Progress --> View Charts
  |--> Notifications / Settings
```

---

## 08_PROJECT_ROADMAP.md

**Phase 1 (Month 1–2):**
- UI/UX Design, Firestore setup, Auth integration
- Food DB initial import (Indian foods)

**Phase 2 (Month 3–4):**
- Meal & Workout logging features
- Dashboard & progress charts
- Step counter integration

**Phase 3 (Month 5):**
- Notifications & Reminders
- Offline caching & sync
- Testing (unit + integration)

**Phase 4 (Month 6):**
- Beta release on Play Store / App Store
- Marketing & feedback collection
- Food database expansion

---

## 09_LEGAL_AND_COMPLIANCE.md

- **Privacy Policy:** Data collected: profile, meals, workouts, steps; storage and usage explained.
- **Terms of Service:** User responsibilities, liability, account management.
- **Data Compliance:** GDPR-like compliance for Indian DPDP Act 2023; encrypted storage.

---

## 10_DEPLOYMENT_AND_MAINTENANCE.md

**Deployment:**
- Frontend: React Native build via Expo / bare workflow
- Backend: Firebase Functions deployment
- Database: Firestore
- Storage: Firebase Storage for images / media
- Notifications: FCM

**Version Control:**
- GitHub repo; Gitflow strategy; PR reviews

**Maintenance:**
- Monthly bug fixes and updates
- Food DB expansion
- Crashlytics monitoring for errors
- Analytics tracking for user engagement

---

**This completes the FLIT developer documentation pack.**

