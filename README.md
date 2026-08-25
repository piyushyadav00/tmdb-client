<h1 align="center">🎬 TMDB Client</h1>
<p align="center">A modern Android movie discovery app built with MVVM, Room, Retrofit, and Dagger</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/MVVM-4285F4?style=flat" />
  <img src="https://img.shields.io/badge/Retrofit-48B983?style=flat" />
  <img src="https://img.shields.io/badge/Room-3DDC84?style=flat" />
  <img src="https://img.shields.io/badge/Dagger-2C2C2C?style=flat" />
</p>

---

## Overview

TMDB Client is a movie discovery app that fetches trending content and actor details from **The Movie Database (TMDb) REST API**. It supports offline access via local caching and reflects live data changes through a reactive, MVVM-driven UI.

## Features

- 🔥 Browse trending movies and TV shows
- 🎭 View detailed actor/cast information
- 📡 REST API integration via Retrofit
- 💾 Offline-first support using Room for local persistence
- 🔄 Dynamic, reactive UI updates on data change
- 🧩 Clean dependency injection using Dagger

## Architecture

The app follows **MVVM (Model-View-ViewModel)** with a clear separation of concerns:

```
UI (Activity/Fragment)
      ↓
ViewModel  →  Repository  →  Retrofit (Remote) / Room (Local Cache)
      ↓
LiveData / StateFlow
```

- **Repository pattern** abstracts data sources (network vs. local DB), enabling offline-first behavior
- **Dagger** manages dependency graphs for network clients, DAOs, and repositories
- **Room** caches API responses for offline access and faster subsequent loads

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| Architecture | MVVM |
| Networking | Retrofit + OkHttp |
| Local Storage | Room |
| Dependency Injection | Dagger |
| API | [TMDb API](https://www.themoviedb.org/documentation/api) |

## Getting Started

### Prerequisites
- Android Studio (latest stable)
- A free [TMDb API key](https://www.themoviedb.org/settings/api)

### Setup
```bash
git clone https://github.com/piyushyadav00/tmdb-client.git
cd tmdb-client
```

Add your TMDb API key to `local.properties`:
```properties
TMDB_API_KEY=your_api_key_here
```

Open the project in Android Studio and run on an emulator or physical device.

## Screenshots

*(Add screenshots here — a home screen, detail screen, and offline mode screen make the strongest impression for recruiters/interviewers)*

## What This Project Demonstrates

- Working with public REST APIs and handling network + caching layers cleanly
- Structuring an Android app for testability and maintainability using MVVM
- Practical dependency injection setup with Dagger
- Offline-first design thinking, relevant to production-scale Android systems

---

<p align="center"><i>Built by <a href="https://github.com/piyushyadav00">Piyush Yadav</a></i></p>
