# P-Play Music Recommendation Application (React / Vite)

A dynamic music recommendation application that provides personalized music discovery by analyzing user preferences and integrating with the Spotify and iTunes APIs. The application generates custom playlists tailored to the user and focuses on performance, responsive design, and a seamless user experience.

### Key Features

**Personalized Playlists:** Generates custom playlists based on user-selected criteria including genres, languages, release years, and favorite artists.

**Spotify Integration:** Features seamless Spotify OAuth login and real-time track fetching directly into the application.

**Music Trivia Game:** An interactive game mode allowing users to guess songs from audio previews, utilizing an iTunes API fallback to ensure track availability.

**Playlist Analytics:** Provides visual breakdowns of playlist characteristics, displaying decade distribution and top artists statistics.

**Advanced Player UI:** A built-in music player equipped with playback controls, a dynamic progress bar, and a 'Like' system for managing favorite tracks.

**Library Management & Social Sharing:** Users can save generated playlists to a personal local library, rename or delete them, and easily share their favorite collections with others via WhatsApp.

### Technologies & Setup

1. **Frontend Architecture:** Built using React, JavaScript, Vite, and Tailwind CSS for a modern, responsive interface. Data is managed using LocalStorage.

2. **Local Environment Setup:** To run the project locally:
   - Clone the repository.
   - Run `npm install` to install dependencies.
   - Create a `.env` file in the root directory and add your Spotify Client ID: `VITE_SPOTIFY_CLIENT_ID=your_id_here`.
   - Start the development server using `npm run dev`.