# Videogame Reviews

An Express app for listing video games and adding reviews to each one. Browse the list of games with release year, ESRB rating, and console, and open any game to see its details and reviews.

**Live demo:** https://videogame-reviews.onrender.com/videogames — browse-only demo with sample games, no sign-in needed. Google login and reviews are temporarily disabled, so the demo shows the game list only. Hosted on Render's free tier, so the first load can take a minute to wake up.

## Screenshot

![Videogame Reviews screenshot](https://imgur.com/QInZCTQ.png)

## Technologies Used

Express, Mongoose, MongoDB, EJS, Passport (Google OAuth), JavaScript, Node.js

## Features

- Browse the list of games (title, release year, ESRB rating, console)
- View details for each game
- Add, edit, and delete games (the demo runs on sample data, so changes don't persist)
- Add a review to any listed game — needs Google sign-in, which is temporarily disabled

## Getting Started (run it locally)

1. Clone the repo and install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file with a session secret (the only variable needed right now — the database and Google login are disabled in the code):

   ```
   SECRET=<any random string>
   ```

3. Start the app:

   ```bash
   npm start
   ```

   The app runs on port 3000 (or `$PORT`).

To re-enable Google login and reviews, uncomment the database and Passport setup in `server.js` and the `passport` require plus the Google routes in `routes/index.js`, then add `DATABASE_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_SECRET`, and `GOOGLE_CALLBACK` to your `.env` file. Note the games controller (`controllers/videogames.js`) still runs on mock data, so adding or editing games won't save until its database calls are restored too — the reviews controller already uses the real model.

## Planning

Trello board with the project's planning: https://trello.com/b/Acy45NUL/sei-project-2

## Next Steps

- Add the functionality to edit a review.

## Screenshots

![Game library](screenshots/video-game-collector.png)
![Writing a review](screenshots/video-game-review.png)
