# Unsent Letters (Express + static frontend)

Write a letter you never intend to send and post it anonymously; read what other people left. A small Express server and three static HTML pages.

## What exists

- `backend/server.js` - Express 5 app. `POST /api/letters` takes `{content, tag}` and returns the stored letter; `GET /api/letters` lists them. Letters live in a JavaScript array in memory, with an incrementing id and an ISO timestamp.
- `frontend/` - plain HTML, CSS and JS: `index.html` to write, `post.html` to submit, `feed.html` to read.
- `.devcontainer/devcontainer.json` for Codespaces.

## Run it

```bash
cd backend
npm install
npm start          # http://localhost:3000
```

Serve `frontend/` with any static server (or open the files) and point the fetch calls at the backend.

## What it does not do

- No database. Every restart wipes every letter, and there is no moderation, rate limit or size limit beyond what the browser sends.
- No accounts, so nothing can be edited or deleted after posting.
- Three other repos in this account are versions of the same idea: [UnsentLetters](https://github.com/Bilal140202/UnsentLetters) and [whispered-words-archive](https://github.com/Bilal140202/whispered-words-archive) (React + Supabase), and [UnsentLetter](https://github.com/Bilal140202/UnsentLetter) (a plan with no code). This one is the Express version.
- The default branch is `jules_wip_1707294779931153083`, not `main`. That is where the code lives.
