# AI-Powered Agile Sprint Planning & Prediction System

This project kickstarts an AI-ready sprint planning tool for Agile teams. At the 40 % milestone it delivers a functional MERN stack application with CRUD task management, a connected MongoDB backend, and a placeholder AI prediction endpoint that returns mock insights ready to be replaced by an ML model in a later phase.

## Features Delivered in Milestone 1 (40 %)
- Fully wired MERN stack with separate `backend` and `frontend` workspaces.
- RESTful task management API (`GET/POST/PUT/DELETE /api/tasks`) backed by MongoDB via Mongoose.
- Placeholder AI endpoint (`GET /api/predict`) returning static completion and risk metrics.
- React dashboard with Tailwind CSS styling, task form, Kanban-style backlog, and Recharts-powered prediction chart.
- Axios-powered API layer with environment-aware base URL.
- Sample seed data (`backend/data/sampleTasks.json`) to help populate the database during development.

## Project Structure
```
project-root/
├── backend/
│   ├── data/
│   │   └── sampleTasks.json
│   ├── models/
│   │   └── Task.js
│   ├── routes/
│   │   └── taskRoutes.js
│   ├── env.sample
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── package.json
│   └── src/
│       ├── components/
│       │   ├── ChartPanel.js
│       │   ├── TaskForm.js
│       │   └── TaskList.js
│       ├── services/
│       │   └── api.js
│       ├── App.js
│       ├── index.css
│       └── index.js
└── README.md
```

## Prerequisites
- Node.js 18+
- npm 9+
- MongoDB Atlas cluster (or compatible MongoDB connection string)

## Backend Setup
1. Clone or download this repository.
2. Copy the backend environment template and fill in your MongoDB credentials:
   ```bash
   cd backend
   copy env.sample .env  # Windows PowerShell: Copy-Item env.sample .env
   ```
   Edit `.env` to include:
   ```
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```
3. Install dependencies and start the development server:
   ```bash
   npm install
   npm run dev
   ```
4. The backend runs at `http://localhost:5000` and exposes:
   - `GET /api/tasks` — list tasks
   - `POST /api/tasks` — create task
   - `PUT /api/tasks/:id` — update task
   - `DELETE /api/tasks/:id` — remove task
   - `GET /api/predict` — returns static prediction JSON (placeholder for future ML)

### Optional: Seed Sample Tasks
Use the `backend/data/sampleTasks.json` file to insert starter tasks through MongoDB Compass, `mongoimport`, or a simple script if desired.

## Frontend Setup
1. Open a new terminal and install frontend dependencies:
   ```bash
   cd frontend
   npm install
   ```
2. (Optional) Create a `.env` file in `frontend/` to override the API base URL:
   ```
   REACT_APP_API_URL=http://localhost:5000/api
   ```
3. Start the React development server:
   ```bash
   npm start
   ```
4. The UI is available at `http://localhost:3000` and automatically proxies API calls to the backend (configure via `REACT_APP_API_URL` if hosting separately).

## Extending with AI (Next Milestones)
- Replace `GET /api/predict` with a real inference pipeline (e.g., fetch features, call an ML model, and respond with probabilistic outcomes).
- Enrich the frontend chart and analytics cards with real prediction data.
- Add authentication, team management, and sprint metrics as needed.

## Scripts
- `backend/npm run dev`: start Express server with Nodemon.
- `backend/npm start`: run Express server without hot reload.
- `frontend/npm start`: start React app with hot reload.
- `frontend/npm run build`: build production bundle.

## Additional Notes
- Tailwind CSS is configured for the React app (`tailwind.config.js`, `postcss.config.js`, and `src/index.css`).
- Axios API client (`src/services/api.js`) centralizes REST calls and uses `REACT_APP_API_URL` when provided.
- Keep both backend and frontend servers running for full functionality.
- Before deploying, ensure you provide a secure MongoDB connection string and add production-ready error handling and validation.

Happy sprint planning!


