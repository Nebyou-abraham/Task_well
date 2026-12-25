# Taskwell

A cross-platform productivity app (React Native, Expo, Firebase) built under NATech Solutions LLC.

## Status

No longer in development. The app reached TestFlight beta.

## Tech stack

Frontend: React Native, Expo

Backend: Firebase (Firestore, Auth)

Deployment: EAS Build (Expo Application Services)

Infrastructure: Cloudflare (landing page and DNS)

Error monitoring: Sentry

## Features in the beta

Task creation and prioritization with minimal input, focus session tracking, a low-distraction UI, user authentication via Firebase Auth, and real-time sync via Firestore.

## Security

Firebase Security Rules lock data to authenticated users only. Auth tokens are managed by the Firebase SDK. API keys live in environment variables, nothing is hardcoded.
