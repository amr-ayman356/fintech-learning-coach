# Fintech Learning Coach

An Arabic, right-to-left learning app for payments and fintech basics. Short lessons, a quiz after each lesson, a searchable glossary, a daily streak and a progress ring. Interface language is Arabic; payment terms such as Interchange, Settlement and KYC stay in English where practitioners use them.

Everything runs in the browser. Progress is kept in the device's local storage, and the app has no backend, no build step and no dependencies. Results can be downloaded as an Excel file.

| Home | Lessons |
|---|---|
| ![Home](docs/home.png) | ![Lessons](docs/lessons.png) |

## Features

- Ten short lessons, each ending with a quiz
- Quiz results with score tracking and average
- Glossary with search
- Daily streak and overall progress
- Reset to the sample progress, download results as Excel
- Audio for every lesson, streamed only when you tap play (play and pause, a seek bar, 1x, 1.25x and 1.5x speed)
- Installable as a PWA and works offline (the audio needs an internet connection)

## Audio

The lesson audio is not part of the app. Each lesson plays a file from this repository's `audio` release (`lesson-1.m4a` to `lesson-10.m4a`), loaded only when the play button is tapped. The page and the Android app stay the same size, and everything except the audio still works offline. To use your own recordings, upload files with the same names to a release and change the `AUDIO` address near the top of the script in `index.html`.

## Add your own content

Lessons, quiz questions and glossary terms live in `data.js`. Edit that file to teach a different topic; no other change is needed.

## Run it

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

The folder is static, so any static host works. For Cloudflare Workers static assets: `npx wrangler deploy`.

## Android

The Releases page has a ready-to-install APK with the same files packaged for offline use. Android asks you to allow installing from your browser or file manager the first time.

## Licence

MIT. See `LICENSE`.
