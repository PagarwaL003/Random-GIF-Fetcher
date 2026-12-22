# Random GIF Fetcher

A React app that fetches random GIFs from the [GIPHY API](https://developers.giphy.com/), either
from anywhere or filtered by a tag you type.

## Features

- **Random GIF:** one click for a new random GIF
- **Tag search:** type a tag (for example *cats* or *cars*) to get a random GIF on that topic
- **Custom hook:** the fetching logic lives in a reusable `useGif` hook shared by both cards
- **Loading spinner** while a GIF is on its way

## Tech stack

React 18 · Axios · Tailwind CSS · GIPHY API · Create React App

## Run locally

Requires Node.js 16 or later.

```bash
git clone https://github.com/PagarwaL003/Random-GIF-Fetcher.git
cd Random-GIF-Fetcher
npm install
npm start
```

The app opens at http://localhost:3000. To use your own key, create one in the
[GIPHY developer dashboard](https://developers.giphy.com/dashboard/) and set `API_key` in
`src/Hooks/useGif.js`.

## Project structure

```text
src/
├── App.js              # Page layout
├── Components/
│   ├── Random.js       # Random GIF card
│   ├── Tag.js          # Tag search card
│   └── Spinner.js      # Loading indicator
└── Hooks/
    └── useGif.js       # Fetches a GIF, optionally by tag
```
