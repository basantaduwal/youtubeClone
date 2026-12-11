# YouTube Clone

A responsive YouTube clone built with React, Vite, React Router, and the YouTube Data API v3.

**Live Demo:** https://youtube-clone-bd10.vercel.app/

## Features

- **Category Feed**: Browse trending/popular videos by category (Home, Gaming, Automobiles, Sports, Entertainment, Tech, Music, Blogs, News) from the collapsible sidebar.
- **Video Player Page**: Watch videos via embedded YouTube player with live view counts, publish timestamps, like counts, channel avatar, subscriber count, video description, and comment threads.
- **Recommended Videos**: Dynamically fetches and links related popular videos by category on the video watch page.

## Tech Stack

- **React 19** (`react`, `react-dom`)
- **React Router 7** (`react-router-dom`)
- **Moment.js** (`moment`) for relative timestamps
- **Vite** for development and production builds
- **Oxlint** for linting

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- A YouTube Data API v3 key

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure your YouTube Data API v3 key in `src/data.js`:
   ```js
   export const API_KEY = "YOUR_YOUTUBE_API_KEY";
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

## Available Scripts

- `npm run dev` — Start the Vite development server
- `npm run build` — Build the production bundle into `dist/`
- `npm run preview` — Preview the production build locally
- `npm run lint` — Run `oxlint` across the project
