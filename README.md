English | [Italiano](README.it.md)

# UrbeMunda – Frontend

UrbeMunda frontend: a web app for users to report waste and for waste collection services to manage those reports.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-757575?logo=angular&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-4285F4?logo=googlemaps&logoColor=white)
![SPA](https://img.shields.io/badge/SPA-555555)

**Authors:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta)), Pietro Pappalepore ([@Darkheart298](https://github.com/Darkheart298))

**Period:** November 2022 – January 2023

## Context

Web app developed with my team for the **Software Engineering** course.

## Features

- Sign-up and login, also with Google
- New report with photo and location
- Map of geolocated reports
- History of your own reports
- Admin dashboard
- Minimal user interface

## Installation

Requirements: Node.js and the running [UrbeMunda backend](https://github.com/urbemunda-project/urbemunda.backend).

```bash
git clone https://github.com/urbemunda-project/urbemunda.frontend.git
cd urbemunda.frontend
npm install
```

Fill in your Google Maps API key in `src/app/configuration.ts` and `src/index.html`.

## Usage

```bash
npm start
```

The app runs on `http://localhost:4200`.

## Versions

| Branch | Content |
|---|---|
| [`main`](../../tree/main) | Final version |
| [`exam`](../../tree/exam) | Version presented at the exam |

## Structure

```
urbemunda.frontend/
└── src/
    ├── app/
    │   ├── account/      # login and sign-up
    │   ├── pages/        # home, report, map, history, profile
    │   ├── components/   # bar and cards
    │   ├── service/      # backend calls
    │   └── interceptor/  # JWT token and errors
    └── assets/           # logo and background
```

## License

MIT
