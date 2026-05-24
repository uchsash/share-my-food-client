# Food Share Project - Client Side

This is the frontend of a full-stack web application built to handle secure food sharing and distribution logistics. This platform provides an intuitive interface for users to share surplus food, minimize waste, and connect with community initiatives.

## Live Application
Check out the deployed site here: 
https://food-share-f0bc8.web.app

## Repository Structure
- `src/` (Components & Pages): Contains modular frontend code structured with React and styled using Tailwind CSS/Shadcn configurations (`components.json`).
- `firebase.json` / `.firebaserc`: Deployment setups and serverless configurations for Firebase hosting and authentication.
- `vite.config.js` / `tsconfig.json`: Build configurations optimizing the development server using Vite and ensuring strict type-safety with TypeScript.
- `package.json`: Project dependencies, build scripts, and node module configurations.

## Tech Stack & Security Features
- **Frontend Architecture:** React built with Vite for optimized, high-performance rendering.
- **Authentication & Security:** Integrated robust user verification via Firebase, supporting secure Google Social Login and Email authentication workflows alongside JWT route protections.
- **State Management & API Consumption:** Structured to securely handle JSON data pipelines passing between user sessions and the backend ecosystem.

## 🔧 Local Installation & Setup
To pull this repository and run the development server locally, execute the following commands in your terminal:

1. Clone the repository to your machine.
2. Install the necessary project dependencies:
   ```bash
   npm install
3. Set up your local environment file (.env.local) with your Firebase credentials.
4. Launch the local Vite development server:
   ```bash
   npm run dev
