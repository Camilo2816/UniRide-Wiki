---
title: UniRide — Project Overview
type: overview
tags: [uniride, swiftui, firebase, mvvm]
related: [concepts/MVVM.md, concepts/Firebase.md, concepts/ServiceLayer.md]
last_updated: 2026-04-22
---

# UniRide — Project Overview

Smart university ride-sharing iOS app connecting student drivers and passengers with AI-powered matching and weather-aware features.

## Stack

| Layer | Technology |
|-------|-----------|
| UI | SwiftUI (iOS 17+) |
| Architecture | MVVM |
| Auth | Firebase Authentication |
| Database | Cloud Firestore |
| Backend logic | Firebase Cloud Functions (Node.js 18+) |
| AI / Chatbot | Google Gemini API |
| Weather | OpenWeatherMap API |
| Min Xcode | 15+ |

## Repository

- Repo: `MovilesGN01/GN1-Swift`
- Main branch: `develop`
- Branching: `main` / `develop` / `feature/*`
- Sensitive files (never committed): `GoogleService-Info.plist`, `.env`

## User Roles

Users can be **driver**, **passenger**, or **both**.

## Core Features

- Ride creation (driver)
- Ride request + accept/reject (driver/passenger)
- Real-time active ride tracking
- Ride history + rating
- AI-powered ride recommendations ([AIRecommendations](features/AIRecommendations.md))
- Weather-aware demand forecasting ([WeatherForecasting](features/WeatherForecasting.md))
- Gemini chatbot for campus commuting ([Chatbot](features/Chatbot.md))

## Key Architectural Rule

> The iOS client **never writes to Firestore directly** for business-logic operations.
> All mutations go through Cloud Functions, which enforce seat counts, duplicate checks, and atomic transactions.

See [MVVM](concepts/MVVM.md), [Firebase](concepts/Firebase.md), [ServiceLayer](concepts/ServiceLayer.md).

## Firestore Collections

| Collection | Purpose |
|-----------|---------|
| `users` | User profiles and role |
| `rides` | Active ride listings |
| `rideRequests` | Passenger requests per ride |
| `rideHistory` | Completed ride records |
| `userAnalytics` | Behavior data for AI |
| `apiLogs` | Cloud Function call logs |
