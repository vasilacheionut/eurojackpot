# EuroJackpot Generator

A simple Romanian web application for generating valid EuroJackpot number combinations.

## Features

- Generates 5 unique main numbers from 1 to 50
- Generates 2 unique star numbers from 1 to 12
- Displays numbers as styled balls
- Keeps the last 10 combinations in history
- Copies the current combination to the clipboard
- Uses the browser Web Crypto API when available
- Responsive interface with no external dependencies

## Usage

Open `index.html` in a browser, or use a static web server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Click **Generează** to generate a new combination. Click **Copiază** to copy the displayed numbers.

## Random numbers

The application uses `window.crypto.getRandomValues()` for random number selection when supported. Otherwise, it falls back to `Math.random()`.

## Disclaimer

This tool only generates random combinations. It does not predict winning results or guarantee prizes.
