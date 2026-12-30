# Profile Cards

A form that becomes a shareable profile card. The Express server tidies and checks what people type, stores each profile and builds every card page as safe HTML.

**Live app:**https://profile-cards-r0so.onrender.com/
**Built for:** Workora Full Stack Development, Task 2 (User Profile Card Generator)

## What it does

- A live preview while you type
- Server-side checks with a message next to each field
- Tidy names and skill lists (no repeats, no stray spaces)
- Every card gets its own page, built on the server, safe against HTML in the form
- Copy a card link to share it

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.

## API

| Method | Address | What it does |
|---|---|---|
| GET | /api/profiles | The 12 newest cards |
| POST | /api/profiles | Makes a card. Answers 201 with the profile and its url, or 400 with `fields` |
| GET | /p/:slug | One card as an HTML page, or a 404 page |

Every error comes back as JSON: `{ "error": "what went wrong" }`.

## How I checked it

- `npm run check` runs check-api.mjs against the running server (add a URL to test the live app).
- The kit checker passed 15 of 15 tests on a local server.

## What this project taught me

I learnt how a Node.js server checks form data, saves it and builds an HTML page from it. Escaping user text was important for safety. Next, I would like to store the data in a real database.
