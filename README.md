# HRMS — Next-Gen HR Management Mobile App

A full-featured HRMS mobile application built with **React Native (Expo)** and **Redux Toolkit**.

The project covers all major screens from the reference design — **Splash → Onboarding → Login → Face Login → OTP → Dashboard → Attendance → Leave → Payroll → Performance → Engagement → Self-Service → Admin** — based on the feature set defined in the HRMS roadmap PDF.

## ✨ Features Covered

### Authentication

* Splash screen
* 3-step onboarding
* Email/password login
* Face login with liveness animation
* OTP verification
* Social login UI

### Home Dashboard

* Personalized greeting header
* Live attendance card
* Quick-action grid
* Holiday reminders

### Attendance

* Check-in / Check-out
* QR code scanning
* GPS-based geo-fenced attendance
* Attendance history
* Attendance regularization

### Leave Management

* Leave balance tracking
* Apply for leave
* Leave history with filters
* Team calendar

### Payroll & Finance

* Take-home salary overview
* Detailed payslip breakdown with donut chart
* Tax planner
* Investment tracker
* OCR-style expense scanning
* Reimbursement tracker with step-by-step progress

### Performance & Growth

* Performance rating summary
* OKRs with progress indicators
* 360° performance reviews
* Appraisal cycle stepper
* Training and certificates
* Career path

### Engagement

* AI HR Assistant chatbot
* Company announcements feed
* Team chat list
* Notifications
* Help desk
* Support ticket submission

### Self-Service

* Employee profile
* Employee documents
* Digital ID card
* Organization chart
* Wellness hub with step tracker
* Rewards & recognition

### Settings

* Dark mode toggle
* Notification settings
* Biometric authentication
* Language selector
* Hindi and regional language placeholders

### Admin

* Leave and expense approval queue
* Admin analytics dashboard

## 🧱 Tech Stack

* **React Native + Expo** (SDK 51)
* **Redux Toolkit** + `react-redux` for state management
* **React Navigation** (`native-stack` + `bottom-tabs`)
* `expo-linear-gradient` for gradients
* `react-native-svg` for custom visuals, QR patterns, donut charts, and ID barcodes
* `@expo/vector-icons` (Ionicons) for icons

The application currently uses **7 Redux slices** with realistic mock data that can be replaced with real API integrations.

## 📂 Project Structure

```text
hrms-mobile-app/
├── App.js
├── app.json
├── babel.config.js
├── package.json
├── assets/                     # App icon, splash screen, favicon
└── src/
    ├── theme/                  # Colors, typography, spacing, shadows
    ├── store/
    │   ├── store.js
    │   └── slices/             # Auth, attendance, leave, payroll,
    │                            # performance, engagement, employee
    ├── components/              # Card, PrimaryButton, ScreenHeader,
    │                            # ProgressBar, Badge, StatCard, ListRow
    ├── navigation/
    │   ├── AppNavigator.js      # Switches between Auth and Main app
    │   ├── AuthNavigator.js
    │   ├── MainTabNavigator.js  # Home / Attendance / AI / Profile
    │   └── RootNavigator.js     # Feature stack screens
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

### Prerequisites

* Node.js 18+
* npm
* Expo Go app on your Android/iOS device
* Android or iOS simulator (optional)

### Installation

```bash
# 1. Install dependencies
npm install

# 2. Start the Expo development server
npx expo start

# 3. Scan the QR code using Expo Go on Android
#    or the Camera app on iOS.
#
#    Alternatively:
#    Press "a" for Android emulator
#    Press "i" for iOS simulator
#    Press "w" for web
```

No backend or API keys are required to run the application.

All screens are connected to Redux and use realistic mock data, allowing the complete flow — from **login → dashboard → all HRMS modules** — to work out of the box.

## 🔌 Connecting a Real Backend

Each screen currently reads data from Redux slices located in:

```text
src/store/slices/
```

To connect the application with the Node.js/MongoDB backend described in the roadmap:

1. Replace the mock `initialState` in each Redux slice with appropriate loading, success, and error states.
2. Add `createAsyncThunk` actions to communicate with the REST or GraphQL APIs.
3. Keep the existing UI components and screens.
4. Update the Redux slices to handle real API responses.

Since the screens already use `useSelector` to consume Redux state, most UI components should not require major changes. The primary changes will be within the Redux slices and API integration layer.

## 🎨 Design System

All colors, spacing, typography, and visual styles are centralized inside:

```text
src/theme/
```

The design system follows the reference UI with:

* Deep blue primary color: `#2451D6`
* Soft blue backgrounds for tags and icons
* White cards with subtle shadows
* Semantic status colors for:

  * Approved
  * Pending
  * Rejected
* Consistent spacing and typography across screens

## 📝 Notes

* Camera, location, and Face ID screens currently use simulated animations and interactions.
* For production implementation, these features can be integrated with:

  * `expo-camera`
  * `expo-location`
  * ML Kit
  * AWS Rekognition
  * A dedicated liveness-detection SDK
* The dark mode toggle is available in Settings, but complete theme switching is not currently implemented.
* Full dark mode support can be added by extending the existing `ThemeContext`.

## 📌 Project Status

The application currently provides a complete **HRMS mobile UI and navigation flow** with Redux-based mock data.

The architecture is designed to allow the mock data layer to be replaced with a **real Node.js + MongoDB backend** without requiring major changes to the existing UI.
