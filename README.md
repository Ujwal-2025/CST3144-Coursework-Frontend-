# CST3144 Coursework – Frontend (Vue.js)

Vue.js web app for booking after-school lessons. All data comes from the Express.js REST API with
`fetch` (promises).

- **Live site (GitHub Pages):** https://ujwal-2025.github.io/CST3144-Coursework-Frontend-/
- **Backend API (render.com):** https://m00xxxxxx-after-school.onrender.com/lessons
- **Backend repo:** https://github.com/Ujwal-2025/CST3144-Coursework-Backend

## Features

- Lesson list (`v-for`) with picture, icon, subject, description, location, price and spaces left
- Sort by subject, location, price or spaces, ascending or descending
- **Search** as you type – the search runs on the server (`GET /search?q=...`)
- **Teacher filter** – choose a teacher to see only their lessons (`GET /teachers/:id/lessons`)
- Add to cart (button disabled, but still visible, when no spaces are left)
- Checkout button in the header: disabled until something is in the cart, toggles between the two pages
- Cart with quantities, totals and a Remove button that gives the space back
- Checkout form: name must be letters only, phone digits only (regular expressions);
  the Confirm button is disabled until both are valid
- Booking: `POST /orders`, then a `PUT /lessons/:id` per lesson with the new number of spaces;
  the confirmation only shows when all of them succeed

## Files

| File | |
|---|---|
| `index.html` | the page and the Vue instance (`data`, `methods`, `computed`, `watch`, `created`) |
| `style.css` | layout and the green checkout theme |

`API_URL` at the top of the `<script>` holds the address of the backend.

## Run locally

Open `index.html` with VS Code **Live Server** (or any static server). It talks to the live API on Render.
To use a local backend instead, temporarily set `API_URL` to `http://localhost:3000` – don't commit that.
