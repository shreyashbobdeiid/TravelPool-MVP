# TravelPool

TravelPool is a responsive prototype for helping budget-conscious airport travellers discover people travelling to similar destinations at similar times, then coordinate a shared taxi. The current experience is centred on arrivals at Delhi Airport.

## Features

- Product landing page with an explanation of the journey-sharing concept
- Journey posting with required-field validation
- Journey editing, deletion, and completed/active status
- Fictional demo traveller profiles
- Destination/locality and date filtering
- Traveller journey-detail views
- Prototype direct messaging interface
- Safety reminders and no public live-location display
- Browser-local persistence for journeys and messages
- Responsive desktop and mobile layout

## Technology stack

- React 19
- TypeScript
- Vite
- Lucide React icons
- CSS for styling and responsive layout
- Browser `localStorage` for prototype persistence

## Installation

Prerequisite: Node.js and pnpm.

```bash
pnpm install
```

## Local development

```bash
pnpm dev
```

Open the local address printed by Vite, usually `http://localhost:5173`.

## Production build

```bash
pnpm build
```

The production files are emitted to `dist/`.

## Vercel deployment readiness

No Vercel configuration file is required for this standard Vite static site. A deployment has not been created because no Vercel credentials or deployment authorization were provided.

To deploy after authorization:

1. Push this project to a Git repository or import the local directory through the Vercel dashboard.
2. In Vercel, create a new project and select the repository/directory.
3. Set the framework preset to **Vite** if it is not detected automatically.
4. Set the install command to `pnpm install`, the build command to `pnpm build`, and the output directory to `dist`.
5. Deploy and use the URL Vercel provides.

Before publishing, run `pnpm build` locally and complete the pending checks in `TravelPool_Submission/03_Evaluation_Report.md`.

## Prototype limitations

TravelPool is a **single-browser prototype**, not a production multi-user platform.

- Journeys and messages are saved only in the current browser's `localStorage`.
- Messages are not delivered to real people or other devices.
- Traveller profiles are fictional demo data.
- There is no backend, authentication, real-user synchronization, identity verification, moderation workflow, payment flow, taxi dispatch, booking system, or GPS discovery.
- The app never exposes live GPS coordinates, exact location, or distance in metres.
- Safety decisions and travel-arrangement verification remain the responsibility of the travellers.
