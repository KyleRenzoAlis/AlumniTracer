# Alumni Career Tracker

A 3-tier React + Tailwind CSS + Firebase web application designed to trace whether graduated alumni are working in professions aligned with their degree programs.

## Architecture (3-Tier)
1. **Presentation Layer (`src/App.jsx`)**: UI forms, directory, career history drawer, and alignment reports.
2. **Business Logic Layer (`src/services/`)**: Enforces validation rules (`end current job first`, `no future dates`, `own record only`) and computes course-alignment analytics.
3. **Data Access Layer (`src/repositories/`)**: Encapsulates Firebase Authentication and Cloud Firestore CRUD operations across the 5 ERD entities (`users`, `programs`, `alumni`, `employment_records`, `career_milestones`).

## Setup & Local Run
1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and fill in your Firebase project credentials:
   ```bash
   cp .env.example .env
   ```
3. Enable **Email/Password** Authentication and **Cloud Firestore** in the Firebase Console.
4. Start the development server:
   ```bash
   npm run dev
   ```
