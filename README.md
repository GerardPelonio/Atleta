# ATLETA — Multi-Sport Performance Analytics & Scouting Platform

A full-stack sports performance tracking, OCR scoresheet processing, tournament management, and athlete scouting platform supporting **Athletes**, **Coaches**, **Tournament Officials**, and **System Administrators**.

## Architecture

- **`Backend/`** — Node.js, Express, TypeScript, Firebase Admin (Firestore & Auth), JWT/OAuth authentication, OCR scoresheet parsing, multi-sport analytics, and tournament bracketing (deployed on Vercel).
- **`Frontend/`** — React Native (Expo) + TypeScript mobile app for **Athletes** and **Coaches** (multi-sport dashboards, sport-specific scouting discovery & numeric filters, team & roster management, OCR & manual match logging, performance portfolios).
- **`Frontend-Web/`** — React + Vite + TypeScript web portal for **Tournament Officials** and **System Administrators** (match & scoresheet verification, OCR mismatch detection, tournament bracketing, coach admission, and dynamic sport management).

## Getting Started

### 1. Backend
```bash
cd Backend
cp .env.example .env
npm install
npm run dev
```

### 2. Mobile App (`Frontend`)
```bash
cd Frontend
cp .env.example .env
npm install
npx expo start
```

### 3. Web Portal (`Frontend-Web`)
```bash
cd Frontend-Web
npm install
npm run dev
```
