# HRMS — Next-Gen HR Management (Mobile App)

React Native (Expo) + Redux Toolkit se bana hua full-featured HRMS mobile app.
Reference image ke saare screens (Splash → Onboarding → Login → Face Login →
OTP → Dashboard → Attendance → Leave → Payroll → Performance → Engagement →
Self-Service → Admin) is project mein cover kiye gaye hain, roadmap PDF ke
feature-set ke hisaab se.

## ✨ Features Covered

- **Authentication**: Splash, 3-step Onboarding, Email/Password Login, Face
  Login (liveness animation), OTP Verification, Social login UI
- **Home Dashboard**: greeting header, live attendance card, quick-action
  grid, holiday reminder
- **Attendance**: Check-in/out, QR Code scan, GPS Geo-fenced attendance,
  attendance history, regularization
- **Leave**: balances, apply leave, leave history with filters, team
  calendar link
- **Payroll & Finance**: take-home salary, payslip breakdown with donut
  chart, tax planner + investment tracker, OCR-style expense scanning,
  reimbursement tracker with step-progress
- **Performance & Growth**: rating summary, OKRs with progress bars, 360°
  review, appraisal-cycle stepper, training & certificates, career path
- **Engagement**: AI HR Assistant chatbot, announcements feed, team chat
  list, notifications, help desk + ticket submission
- **Self Service**: profile, documents, digital ID card, org chart,
  wellness hub (step tracker), rewards & recognition
- **Settings**: dark-mode/notification/biometric toggles, language
  selector (Hindi + regional placeholders)
- **Admin**: approvals queue (leave/expense), admin analytics dashboard

## 🧱 Tech Stack

- **React Native + Expo** (SDK 51)
- **Redux Toolkit** + `react-redux` for state (7 slices with realistic mock
  data — swap with real API calls later)
- **React Navigation** (native-stack + bottom-tabs)
- `expo-linear-gradient`, `react-native-svg` for visuals (gradients, QR
  pattern, donut chart, ID barcode)
- `@expo/vector-icons` (Ionicons) throughout

## 📂 Project Structure

```
hrms-mobile-app/
├── App.js
├── app.json
├── babel.config.js
├── package.json
├── assets/                     # icon, splash, favicon
└── src/
    ├── theme/                  # colors, typography, spacing, shadows
    ├── store/
    │   ├── store.js
    │   └── slices/             # auth, attendance, leave, payroll,
    │                            # performance, engagement, employee
    ├── components/              # Card, PrimaryButton, ScreenHeader,
    │                            # ProgressBar, Badge, StatCard, ListRow
    ├── navigation/
    │   ├── AppNavigator.js      # switches Auth <-> Main app
    │   ├── AuthNavigator.js
    │   ├── MainTabNavigator.js  # bottom tabs: Home / Attendance / AI / Profile
    │   └── RootNavigator.js     # all feature stack screens
    └── screens/
        ├── Auth/
        ├── Home/
        ├── Attendance/
        ├── Leave/
        ├── Payroll/
        ├── Performance/
        ├── Engagement/
        ├── SelfService/
        ├── Settings/
        └── Admin/
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18+, npm, and the Expo Go app on your phone (or an
Android/iOS simulator).

```bash
# 1. Install dependencies
npm install

# 2. Start the Expo dev server
npx expo start

# 3. Scan the QR code with Expo Go (Android) or Camera app (iOS)
#    — or press "a" for Android emulator / "i" for iOS simulator / "w" for web
```

No backend/API keys are required to run the app — every screen is wired to
Redux with realistic mock data so the whole flow (login → dashboard → every
module) works out of the box.

## 🔌 Connecting a Real Backend

Every screen reads from Redux slices in `src/store/slices/`. To connect the
Node.js/MongoDB backend described in the roadmap:

1. Replace the mock `initialState` in each slice with an empty/loading state.
2. Add `createAsyncThunk` actions that call your REST/GraphQL API.
3. Keep the existing UI — it already renders from `useSelector`, so screens
   don't need to change, only the slices do.

## 🎨 Design System

All colors, spacing and typography live in `src/theme/`. The palette follows
the reference UI: deep blue primary (`#2451D6`), soft blue backgrounds for
tags/icons, white cards with soft shadows, and semantic greens/oranges/reds
for status badges (approved/pending/rejected).

## 📝 Notes

- Camera/Location/Face-ID screens use simulated animations (no native ML) —
  swap in `expo-camera`, `expo-location`, and a liveness-detection SDK
  (AWS Rekognition / ML Kit) for production, as outlined in the roadmap doc.
- Dark mode toggle exists in Settings but full theme-switching is not wired
  yet — extend `ThemeContext` if needed.
# hr--mobile-app
