# Math Battle: Brain Trainer

A falling-bubble mental math game built with React and an Express + MongoDB auth backend. Solve each equation before it hits the ground.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)

---

## Gameplay

- A new equation bubble (for example `7 * 3`) drops from a random spot at the top of the screen every 3 seconds.
- Each bubble uses two random numbers from 1 to 10 and one of `+`, `-`, `*`, `/`.
- Type the answer and press **Enter**. A correct answer pops the matching bubble and adds **100 points**.
- You start with **3 lives**. Each bubble that reaches the bottom costs one life.
- When all lives are gone, a **Game Over** screen shows your score, with **Try again** and **Return to Menu** options.
- You can **Pause** and **Resume** at any time; the answer box is disabled while paused.

> Answers must match exactly, so subtraction can be negative and division can be a decimal (for example `7 / 2` = `3.5`).

---

## Features

**Authentication (backend)**
- Sign up with name, email and password; duplicate emails are rejected.
- Passwords are hashed with **bcrypt** before being stored in MongoDB.
- Sign in checks the password and returns a **JWT** that expires in 1 hour. The frontend saves it in `localStorage`.

**Frontend**
- Sign Up and Sign In pages with **Framer Motion** animations.
- After signing in, a **dashboard** ("Train Your Brain") with game cards that open the math game.
- The leaderboard panel on the dashboard is a UI placeholder marked "Arive Soon"; it is not connected to any data yet.
- The game itself: falling bubbles, live score, heart-based lives, pause/resume, and a game-over overlay.
- Styled with **Tailwind CSS v4**; icons from **lucide-react**.

---

## Tech Stack

| Layer    | Technologies |
|----------|--------------|
| Frontend | React 19, Vite 7, React Router 7, Tailwind CSS 4, Framer Motion, Axios, lucide-react |
| Backend  | Node.js, Express 5, Mongoose 9, bcrypt, jsonwebtoken, cors, dotenv |
| Database | MongoDB (stores user accounts only) |
| Tooling  | ESLint, nodemon |

---

## Project Structure

```
Math-game-brain-trainer/
├── README.md
└── Brain Training Game/
    ├── backend/
    │   ├── app.js              # Express server: signup/signin routes + MongoDB connection
    │   ├── models/
    │   │   └── User.js         # Mongoose schema: name, email (unique), password
    │   └── package.json
    └── frontend/
        ├── index.html
        ├── vite.config.js
        ├── package.json
        └── src/
            ├── main.jsx        # Mounts the app inside BrowserRouter
            ├── App.jsx         # Route definitions
            ├── index.css       # Tailwind import + global styles
            ├── assets/
            │   └── image.png   # Game card image
            └── components/
                ├── Signup.jsx
                ├── Signin.jsx
                ├── Deshboard.jsx       # Dashboard with game cards + leaderboard placeholder
                ├── MathExpretion.jsx   # The math game
                └── other/
                    ├── GameCard.jsx
                    └── GameOver.jsx
```

### Frontend routes

| Path         | Page |
|--------------|------|
| `/`          | Redirects to `/signup` |
| `/signup`    | Create an account |
| `/signin`    | Log in |
| `/home`      | Dashboard |
| `/math-game` | The game |

---

## API Endpoints

Base URL: `http://localhost:5000`

| Method | Endpoint       | Request body                  | Success response |
|--------|----------------|-------------------------------|------------------|
| POST   | `/user/signup` | `{ name, email, pass }`       | `201` with text `User Crearted Successfully` |
| POST   | `/user/signin` | `{ email, pass }`             | `201` with JSON `{ mss, token }` |

Errors: `400` for an already registered email, an unregistered email or a wrong password; `500` for server errors.

---

## Getting Started

### Prerequisites
- Node.js 20.19 or later (required by Vite 7)
- A MongoDB database (local install or MongoDB Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/Tripti129/Math-game-brain-trainer.git
cd "Math-game-brain-trainer/Brain Training Game"
```

### 2. Start the backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (see [Environment Variables](#environment-variables)), then run:

```bash
node app.js
# or, with auto-reload:
npx nodemon app.js
```

You should see `Connect to database` followed by `server Start on PORT 5000`.

### 3. Start the frontend

In a second terminal:

```bash
cd "Brain Training Game/frontend"
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

---

## Environment Variables

Create `Brain Training Game/backend/.env`:

```env
PORT=5000
DBURL=mongodb://localhost:27017/<your-database-name>
JWT_SECRET=<your-long-random-secret>
```

| Variable     | Purpose |
|--------------|---------|
| `PORT`       | Port the Express server listens on. Use `5000`, because the frontend calls `http://localhost:5000`. |
| `DBURL`      | MongoDB connection string. |
| `JWT_SECRET` | Secret used to sign JWTs. |

Do not commit your `.env` file.

---

## Future Improvements

- Protect `/home` and `/math-game` so only signed-in users can open them, using the stored JWT.
- Save scores to MongoDB and track each player's best score.
- Connect the leaderboard (All Time / Week / Month) to real score data.
- Add more games, such as the Memory category shown in the dashboard filters.
- Difficulty levels and faster bubbles as the score increases.
- Read the API base URL from a Vite environment variable instead of hardcoding it.
- Make the game and dashboard layouts work on mobile screens.

---

## Author

**Tripti Mittal**, B.Tech Computer Science & Engineering student

- GitHub: [@Tripti129](https://github.com/Tripti129)
- LinkedIn: [Tripti Mittal](https://www.linkedin.com/in/-tripti-mittal)
