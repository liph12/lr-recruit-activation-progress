---
tags: [overview, lr-recruit-activation-progress]
---
# LR Recruit Activation Progress

React 19 + TypeScript + Vite SPA (MUI 7, styled-components, react-router 7, axios) for onboarding/activating Leuterio Realty recruits: webinar, FIRE training courses, exams, certificates.

## Routes ([[App]])
- `/welcome` → MainLayout
  - index → Welcome
  - `get-started` → GetStarted
  - `fire` → TrainingNavbarLayout
    - index → TrainingCourses
    - `training/:course_id` → Training
    - `training/rent` → RentPHTraining (rent manager exam, posts to `/integration/agent/submit-rent-exam`)

## Architecture
- `src/providers/AppProvider.tsx` — context: `user`, `authToken` (localStorage `authToken`), `desktop` breakpoint; fetches `/agent/auth`.
- `src/hooks/useAxios.ts` — axios to `https://leuteriorealty.com/api` with Bearer token.
- `src/hooks/useExternalAxios.ts` — axios to `https://realestatetraining.ph/api/` using an `x-api-key` header (key is hardcoded in source; consider moving to env).
- `src/types/` — `user.ts` (User, Confirmation, AccountType), `course.ts` (Course, Score, Questionaire).
- `src/components/` — layouts, ExamResultModal, PresentationPDF (react-pdf), DownloadFIRECertificateButton, loaders, styled utils.
- `src/pages/` — Welcome, GetStarted, Webinar*, Training*, Exam, RentPHTraining, UploadAvatar, AccountDefault, BackToLogin.

## Graph
Auto-generated notes (one per symbol/file, plus `_COMMUNITY_*` clusters and `graph.canvas`) come from `graphify export obsidian`. See also `../graphify-out/GRAPH_REPORT.md`.
