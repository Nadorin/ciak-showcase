<p align="center"><img src="docs/logo.png" width="140" alt="Ciak! logo"></p>

# Ciak! 🎬

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/TMDB-01B4E4?logo=themoviedatabase&logoColor=white" alt="TMDB">
</p>

**A daily movie-guessing game for Android**, designed and built solo by Pietro Dondi for the Mobile Systems Programming course (B.Sc. in Computer Science, University of Parma, 2026/27).

> This repository is a showcase of the project: it describes its features and architecture.
> The source code is private and available on request: pdondi42@gmail.com

<p align="center">
  <img src="docs/screenshot-1.png" width="200" alt="Home">
  <img src="docs/screenshot-2.png" width="200" alt="Game in progress">
  <img src="docs/screenshot-3.png" width="200" alt="Clues">
  <img src="docs/screenshot-4.png" width="200" alt="Game over">
</p>

## Demo

▶️ [Watch the demo video](YOUR-YOUTUBE-LINK)

## How it works

Ciak! is a daily movie trivia game: every day there is a new secret film to guess, using the hints each guess gives you about the film's attributes. You have ten tries. Good luck!

Each guess is compared with the secret film attribute by attribute: director, cast, genres, year, box office, rating, age rating and country. Every attribute is marked as exact, close, far or missing, and on numeric values an arrow tells you whether to aim higher or lower. After the 3rd, 5th, 7th and 9th guess you unlock a clue of your choice.

| Marking | Meaning |
| --- | --- |
| ⬛ Black | exact match |
| 🟧 Orange | close: right direction, small gap |
| ⬜ Outlined | far: follow the arrow |
| ┄ Dashed | not in the secret film |

## Features

- The same film of the day for everyone, picked automatically by the backend; a new one every midnight (UTC)
- Sign-up, login and password recovery via deep link
- Clues saved on the server, with unlock thresholds checked server-side
- End-of-game report with aggregated community stats
- History with a calendar of past games and win streaks
- Result sharing as a spoiler-free, ticket-shaped image
- Daily reminder if today's game isn't finished yet

## Tech stack

| Area | Technologies |
| --- | --- |
| Android app | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM, StateFlow, coroutines |
| Networking | Retrofit, OkHttp, kotlinx.serialization, Coil |
| Backend | Supabase: Auth, PostgreSQL, Row Level Security, RPC functions, Edge Functions (Deno/TypeScript), pg_cron, pg_net, Vault |
| Android components | AlarmManager, BroadcastReceiver, FileProvider, deep links |
| External data | TMDB (The Movie Database) API through a server-side proxy |
| Tools | Android Studio, Gradle, Git |
| Design and AI | Figma Make, Claude Design, Claude Code |

## Design

I designed Ciak!'s UI/UX myself, with a retro movie-theater look: "ADMIT ONE" tickets, film strips and vintage typefaces (Limelight, Oswald, Special Elite, Yellowtail).

- **From prototype to code.** I explored the interface with Figma Make and Claude Design, then built it in Jetpack Compose with a custom retro theme.
- **Built-in tutorial.** The "How to play" screen explains the rules with real example cards.
- **Cards you can read at a glance.** Each attribute of a guess has its own marking (exact, close, far, missing), and arrows show the direction on numeric values.
- **Spoiler-free sharing.** At the end of a game, the result is shared as a ticket-shaped image that shows your tries but not the film.

<p align="center">
  <img src="docs/come-si-gioca.png" width="230" alt="How to play tutorial">
  &nbsp;&nbsp;
  <img src="docs/condivisione.jpg" width="300" alt="Ticket-shaped share image">
</p>

## Architecture

<p align="center"><img src="docs/architettura.png" width="700" alt="Ciak! MVVM architecture"></p>

### Security: the client never decides the outcome of a game

- **Server-side game logic.** The server compares every guess with the secret film, counts the tries and closes the game.
- **Row Level Security on every table.** The client can only read its own data and can only write through *security definer* RPC functions.
- **No spoilers.** The secret film can't be read directly and future dates are denied; games, guesses and clues are only accepted for today's game.
- **A vulnerability found and fixed.** The game-creation function used to accept any date, so calling the API by hand could reveal tomorrow's film in advance. It now only accepts the current day according to the server's clock.
- **Secrets stay out of the app.** The TMDB token only exists as a secret of the `tmdb-proxy` Edge Function; the scheduled job's secrets live in Supabase Vault.
- **Aggregated stats only.** Community data returns aggregated numbers, never individual players' data.
- **Automatic film of the day.** A pg_cron job calls the `pick-daily-movie` Edge Function, which picks the film of the day from TMDB.
- **Sessions.** PKCE authentication with Supabase Auth, and automatic session refresh when the server returns 401.

## What I learned

- **Working with AI tools across the whole project:** Figma Make and Claude Design to prototype the interface, Claude Code as an assistant during development.
- **Integrating a REST API through a server-side proxy:** the app calls the `tmdb-proxy` Edge Function, which adds the token and forwards the request to TMDB, so no key ever ships in the client.

## Credits

Movie data and images provided by [TMDB](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.

## Contact

Pietro Dondi · pdondi42@gmail.com
