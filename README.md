# ayat-repeat

Initial assessment project for the **Full Stack Engineer** role at **Quran Foundation**.

## Overview

`ayat-repeat` is a web application built to support verse repetition and memorization workflows. Replace this section with a short summary of the core user flow, key features, and any specific requirements from the assessment prompt.

## Tech Stack

- **Frontend:** <!-- e.g., Next.js / React / TypeScript / Tailwind CSS -->
- **Backend / API:** <!-- e.g., Node.js / Express / Next.js Route Handlers -->
- **Database / State:** <!-- e.g., PostgreSQL / SQLite / Local Storage -->
- **External APIs:** <!-- e.g., Quran.com API -->

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm / pnpm / yarn

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ayat-repeat
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env.local
   ```
   Fill in any required API keys or configuration values in `.env.local`.

4. Run the development server:
   ```bash
   npm run dev
   ```

Open `http://localhost:3000` (or the port shown in your terminal) to view the app.

## Project Structure

```text
ayat-repeat/
├── src/          # Application source code
├── public/       # Static assets
├── .env.example  # Example environment variables
└── README.md
```

## Key Decisions & Trade-offs

Document notable architectural choices, edge cases handled, or features deferred due to time constraints:

- **Data fetching & caching:** <!-- Explain how verses/audio/data are fetched or cached -->
- **State management:** <!-- Explain how repetition counts, active ayah, or settings are tracked -->
- **Accessibility & UI:** <!-- Note RTL/Arabic typography, keyboard shortcuts, or responsive layout choices -->

## Future Improvements

- Add persistent user progress or custom presets
- Expand test coverage (unit and integration tests)
- Refine performance and offline support
