# Chapter 4 - Client-Side Rendering Simple Frontend

A standalone React application demonstrating client-side rendering performance concepts.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Start the development server:

```bash
npm run dev
```

The app will be available at `http://localhost:1234`

## Build

To build for production:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## Run with Server

To run with the custom server (includes `/go-to-work` route):

```bash
npm run start
```

The server will be available at `http://localhost:3000`

## Project Structure

- `pages/` - React page components
- `frontend/` - Shared UI components, icons, patterns, and utilities
- `assets/` - Static assets including the legacy `main.js` file
- `server.ts` - Custom Hono server for serving the application

## Technologies

- React 18
- Vite
- TypeScript
- Tailwind CSS
- Radix UI (for dropdown menu)
- Hono (for server)
