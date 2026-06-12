# P-Play — Music Recommendation App

A personalized music discovery platform built with React and Vite. P-Play connects to the Spotify and iTunes APIs to generate custom playlists based on your taste in genres, languages, release eras, and favorite artists.

## Features

- **Personalized playlists** — filter by genre, language, release decade, and favorite artists
- **Spotify OAuth login** — authenticate and fetch real-time tracks directly from Spotify
- **iTunes API fallback** — seamlessly switches to iTunes when Spotify data is unavailable
- **Music trivia game** — interactive song-guessing game using audio previews
- **Playlist analytics** — visual breakdown by decade distribution and top artists
- **Built-in player** — playback controls, dynamic progress bar, and track favoriting
- **Local library** — save, rename, and delete playlists stored in LocalStorage
- **WhatsApp sharing** — share playlists with friends in one click

### Supported Genres

Ambient · Afrobeats · Blues · Classical · Country · Dance/EDM · Electronic · Folk · Funk · Hip-Hop · House · Indie · Israeli · Jazz · K-Pop · Latin · Lo-Fi · Metal · Pop · Punk · R&B · Rap · Reggae · Rock · Soul · Techno

## Tech Stack

| Layer | Technology |
|---|---|
| UI | React 19, Tailwind CSS v4 |
| Build | Vite |
| Icons | Lucide React |
| Notifications | React Hot Toast |
| Testing | Vitest, Testing Library |
| Linting | ESLint |
| Persistence | LocalStorage |

## Getting Started

### Prerequisites

- Node.js 18+
- A [Spotify Developer](https://developer.spotify.com/dashboard) account with a registered app

### Installation

```bash
git clone https://github.com/NirLevy7/P-Play-music-recommendation-app.git
cd P-Play-music-recommendation-app
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_SPOTIFY_CLIENT_ID=your_spotify_client_id_here
```

> The `VITE_` prefix is required for Vite to expose the variable to the browser.

### Running Locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Building for Production

```bash
npm run build
npm run preview
```

## Testing

```bash
npm test                # run all tests
npm run test:ui         # run tests with interactive UI
npm run test:coverage   # generate a coverage report
```

## Project Structure

```
src/
├── components/         # Reusable UI components
│   └── onboarding/     # Welcome and onboarding screens
├── main.jsx            # App entry point
public/
└── assets/             # Genre cover images
```
