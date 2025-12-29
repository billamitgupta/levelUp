# Level Up - Solo Leveling Gamification App

A gamification app inspired by Solo Leveling with cyberpunk aesthetics. Track your progress, complete quests, avoid penalties, and unlock rewards!

## Features

- 🎮 **Quests** - Add tasks that earn you points
- 💀 **Penalties** - Set consequences for bad habits
- 🏆 **Achievements** - Unlock rewards at point milestones
- 📊 **Level System** - Progress through ranks like a hunter
- 🔥 **Login Streaks** - Bonus points for daily logins
- 🌆 **Cyberpunk Theme** - Stunning neon aesthetics

## Quick Start

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (or local MongoDB)

### Installation

```bash
# Install all dependencies
cd levelup
npm run install:all
```

### Development

```bash
# Run both server and client
npm run dev
```

Or run separately:

```bash
# Terminal 1 - Backend
cd server
npm run dev

# Terminal 2 - Frontend
cd client
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## Default Achievements

| Points | Reward |
|--------|--------|
| 5,000 | 🕶️ Rayban Meta Glass |
| 10,000 | 🚁 DJI Drone |
| 25,000 | 💻 MacBook Pro |
| 50,000 | 🏍️ Motorcycle |
| 100,000 | 🚗 Porsche Car |

## Tech Stack

- **Frontend**: React + Vite
- **Backend**: Node.js + Express
- **Database**: MongoDB
- **Styling**: Custom Cyberpunk CSS

## Deployment

### Render.com (Recommended)

1. Create a new Web Service for the backend
2. Create a new Static Site for the frontend
3. Set environment variables

### Environment Variables

Backend (.env):
```
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
PORT=5000
```

Frontend (.env):
```
VITE_API_URL=your_backend_url
```
# levelUp
