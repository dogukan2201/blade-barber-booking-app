<div align="center">

# Blade — Barber Booking App

**A mobile app for booking barber appointments, with separate experiences for customers and barbers.**

![Expo](https://img.shields.io/badge/Expo_SDK_52-000020?style=flat-square&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NativeWind](https://img.shields.io/badge/NativeWind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk_Auth-6C47FF?style=flat-square&logo=clerk&logoColor=white)

</div>

---

## Overview

Blade lets customers find a barber, browse hairstyles and book an appointment in a few taps. Barbers get their own app area to manage the day's schedule and incoming appointments. The app is built with Expo Router and uses role-based route groups for the two user types.

## Features

**Customers**
- Onboarding and sign-in / sign-up with Clerk
- Home screen with quick access and popular barbers
- Barber list with filters (price, experience, location, specialty)
- Hairstyle catalog by category
- Barber detail page and appointment booking

**Barbers**
- Daily program and summary cards on the home screen
- Appointment calendar with date selector, search and status filters
- Create appointments manually
- Profile and showcase (presentation) screens

## Tech Stack

| Area | Tools |
| --- | --- |
| Framework | Expo SDK 52, React Native 0.76, Expo Router |
| Language | TypeScript |
| Styling | NativeWind (Tailwind CSS), Moti, Reanimated |
| Auth | Clerk (`@clerk/clerk-expo`) + Expo Secure Store |
| UI | React Native Calendars, date pickers, modals, Swiper |

## Project Structure

```
app/
├── (auth)/                 # welcome, sign-in, sign-up
└── (root)/
    ├── (customer)/(tabs)/  # home, barbers, catalog, profile
    ├── (customer)/[id].tsx # barber detail
    └── (barbers)/(tabs)/   # home, appointment, presentation, profile
components/                 # Barber, Customer, Profile and common components
constants/                  # Sample data and option lists
```

## Getting Started

```bash
git clone https://github.com/dogukan2201/BladeMobileApp.git blade-barber-booking-app
cd blade-barber-booking-app
npm install
```

Create a `.env` file in the project root:

```env
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

Then start the app:

```bash
npx expo start
```

Open it in Expo Go, an Android emulator or an iOS simulator.

> Barbers, services and appointments currently come from sample data in `constants/`.

## Author

**Doğukan Öztürk** · [dogukanozturk.net](https://www.dogukanozturk.net) · [LinkedIn](https://www.linkedin.com/in/dogukan-ozturk-862497221/)
