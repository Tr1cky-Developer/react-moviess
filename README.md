<div align="center">

# Movie Search

Search movies and TV series by title with React and the OMDb API.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=20232A)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=20232A)
![API](https://img.shields.io/badge/Data-OMDb-263238)

</div>

## Overview

Movie Search is a small React app for finding movie and series titles. It loads a sample search on startup, then lets you search the OMDb catalogue and filter results by type.

## Features

- Search for a title using the OMDb API.
- Filter results by all types, movies, or series.
- Browse results with poster, title, year, and type.
- Show a fallback image when a title has no poster.

## Built with

- React 18
- JavaScript
- HTML and CSS
- OMDb API

## Run locally

### Requirements

- Node.js and npm
- An API key from [OMDb API](https://www.omdbapi.com/apikey.aspx)

### Setup

```bash
git clone https://github.com/Tr1cky-Developer/react-moviess.git
cd react-moviess
npm install
```

Create a `.env` file in the project root and add your API key:

```env
REACT_APP_API_KEY=your_omdb_api_key
```

Start the development server:

```bash
npm start
```

The app opens at [http://localhost:3000](http://localhost:3000).

## Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Run the app locally in development mode. |
| `npm test` | Start the Create React App test runner. |
| `npm run build` | Create an optimized production build. |

## API key note

The app runs in the browser, so a React environment variable is included in the generated client bundle. Do not put credentials or other sensitive secrets in this value. Keep your local `.env` file out of commits.

## Attribution

Movie data is provided by [OMDb API](https://www.omdbapi.com/).
