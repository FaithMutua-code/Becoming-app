# BECOMING — Your Life. Your Goals. Your Growth.

**BECOMING** is an Android personal growth and life-management application built to help you move from intention to daily action—combining structured planning, goal & habit tracking, private journaling, and a practical AI assistant in one cohesive, offline-friendly space.

> **Note on this repository:** This public repository hosts the **BECOMING Android APK**, **real app screenshots**, and **product documentation** for easy sharing and testing. Application source code is kept in a private repository.

---

## Download & Install (Android)

- **APK File:** [`becoming.apk`](./becoming.apk) (~18.8 MB)
- **Package ID:** `com.becoming.app`
- **Minimum Android Version:** Android 7.0 (API 24) or higher

### Installation Steps
1. Download [`becoming.apk`](./becoming.apk) onto your Android device.
2. Open the downloaded file from your Notifications or File Manager.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Tap **Install**, then open **BECOMING** and create your account or sign in.

---

## What BECOMING Does

### 1. Welcoming Onboarding & Authentication
- Three-step onboarding introducing BECOMING's purpose and philosophy.
- Email/password sign-up and sign-in with **show/hide password**, **password strength meter**, **OTP-based password recovery**, and **session persistence**.
- Google sign-in support where configured.

### 2. Home Dashboard
- Personalized first-name greeting and daily overview.
- Quick-glance progress across today's tasks, active goals, habits, and recent reflections.
- Clean Light and Dark mode designs with customizable accent colors.

### 3. Daily Planner
- Organize tasks by day and time block.
- Track completed vs. unfinished tasks and reschedule smoothly.
- Designed to turn daily intentions into concrete, manageable steps.

### 4. Growth: Goals, Milestones & Habits
- Break long-term goals down into actionable milestones.
- Build and track daily habits with streak visibility and non-judgmental consistency tracking.
- Unified **Growth** hub supporting both Light and Dark themes.

### 5. Private Journal
- Record daily progress, what you accomplished, what remained unfinished, what you learned, and what you want to improve.
- **Private by default:** Your journal entries stay private unless you explicitly choose to share context with BECOMING AI.

### 6. BECOMING AI — Practical Assistant & Bible Study Support
BECOMING AI is designed around a clear principle: **Let humans reflect. Let AI assist. Let the user decide.**
- **Practical Planning & Improvement:** Suggests realistic schedule adjustments, study routines, and habit strategies based on what you choose to share.
- **Voice Input:** Hands-free speech input with a custom cat-themed microphone control.
- **Bible Study Mode:** Helps organize Bible reading plans, study schedules, historical context, and personal study notes without claiming personal spiritual revelation.
- **User Approval Required:** AI never modifies your tasks, goals, or schedules without your confirmation.

### 7. Offline-First Experience
- View your cached tasks, goals, habits, and journal entries even without an internet connection.
- Make updates offline—changes queue and sync automatically when your connection returns, with clear, friendly connection messages.

### 8. Profile, Customization & Account Control
- **Edit Profile:** Update your display name and personal details.
- **Theme & Accent Colors:** Switch between **Light**, **Dark**, and **System** themes, and personalize your accent color in Settings.
- **Account Management:** Full self-service **Change/Reset Password** and **Delete Account** support.

---

## App Screenshots (Real Emulator Captures)

### Onboarding & Authentication

| Screen 1 — Introducing BECOMING | Screen 2 — The BECOMING Experience | Screen 3 — Welcome |
| :---: | :---: | :---: |
| ![Onboarding 1](screenshots/onboarding-1.png) | ![Onboarding 2](screenshots/onboarding-2.png) | ![Onboarding 3](screenshots/onboarding-3.png) |

| Create Account | Sign In |
| :---: | :---: |
| ![Register](screenshots/register.png) | ![Login](screenshots/login.png) |

---

### Home Dashboard (Light & Dark Mode)

| Home — Light Mode | Home — Dark Mode |
| :---: | :---: |
| ![Home Light](screenshots/home-light.png) | ![Home Dark](screenshots/home-dark.png) |

---

### Planner, Growth & Journal

| Daily Planner | Growth — Light Mode | Growth — Dark Mode | Private Journal |
| :---: | :---: | :---: | :---: |
| ![Planner](screenshots/planner.png) | ![Growth Light](screenshots/growth-light.png) | ![Growth Dark](screenshots/growth-dark.png) | ![Journal](screenshots/journal.png) |

---

### BECOMING AI & Settings

| BECOMING AI — Start | BECOMING AI — Response | Settings — Light Mode | Settings — Dark Mode |
| :---: | :---: | :---: | :---: |
| ![AI Start](screenshots/ai-start.png) | ![AI Response](screenshots/ai-response.png) | ![Settings Light](screenshots/settings-light.png) | ![Settings Dark](screenshots/settings-dark.png) |

---

## Built With

- **Mobile:** Kotlin & Jetpack Compose (Material 3)
- **Backend & Auth:** Supabase (Auth, Postgres, Edge Functions)
- **AI Integration:** Server-side Edge Function proxy with user-controlled context permissions

---

**BECOMING — Your life. Your goals. Your growth.**
