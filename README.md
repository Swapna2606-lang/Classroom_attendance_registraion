# Classroom Intelligence Studio

A real-time, AI-powered classroom engagement analytics and teacher insights dashboard. 

This application simulates a cutting-edge classroom monitoring stack, replicating the behavior of local AI observers (like OpenCV face mapping), real-time data streaming to BigQuery, BigQuery ML predictive modeling, and generative AI pedagogical coaching into a single cohesive full-stack web application.

## Features

* **Real-time AI Observer (Simulated):** Uses your device's webcam to track facial framing locally, assigning simulated engagement scores and streaming them to the server just like a python OpenCV observer.
* **Telemetry Event Dispatcher:** Manually trigger classroom events (focus high, flag confusion, raise hand, mark absent) to instantly populate the analytics dashboard.
* **BigQuery Dashboard Simulation:** View aggregated real-time statistics including attendance summaries, average engagement indices, and individual student status cards.
* **BigQuery ML Predictor:** A mathematical simulation of a BigQuery Logistic Regression model (`LOGISTIC_REG`) that forecasts student burnout risk based on engagement metrics and absent counts.
* **Gemini AI Classroom Coach:** Leverages the Gemini API to analyze current classroom statistics and generate context-aware, actionable pedagogical recommendations directly to the teacher. Includes a simulated fallback if API quota is exceeded or keys are unavailable.

## Tech Stack

* **Frontend:** React, TypeScript, Tailwind CSS, Vite, Lucide Icons, Framer Motion
* **Backend:** Node.js, Express
* **AI:** Google GenAI SDK (`@google/genai`) for Gemini 3.5 Flash

## Configuration

This project requires a Gemini API key for the AI Coaching feature to function with live data.

1. Obtain a Gemini API key from Google AI Studio.
2. In the AI Studio platform, configure your `GEMINI_API_KEY` via the Secrets/Environment Variables panel. 
   *(Alternatively, if running locally, create a `.env` file with `GEMINI_API_KEY=your_key_here`)*

If the API key is missing or quota is exceeded, the application gracefully degrades to using built-in, high-quality simulated recommendations.

## Running the Application

This is a full-stack application. `npm run dev` in this environment uses `tsx` to run the backend `server.ts` file, which maps Vite middleware to serve the React frontend alongside the Express API routes.

```bash
# Install dependencies
npm install

# Run the development server
npm run dev

# Build for production
npm run build

# Start the production server
npm run start
```

## System Architecture

The application is built on a resilient, single-deployment full-stack pattern utilizing a Node.js/Express backend and a React/Vite frontend. The architecture is designed to handle rapid data streaming, real-time AI computer vision processing, and dynamic dashboard rendering.

### High-Level Component Diagram

1. **Client-Side SPA (React / Vite)**
   - **Video/Canvas Subsystem:** Manages real-time webcam streams and extracts image frames via HTML5 Canvas.
   - **Event Telemetry Dispatcher:** Simulates edge-device classroom events (e.g., streaming focus drops, hand-raising events) and posts them to the backend via standard REST patterns.
   - **Dashboard UI:** Subscribes to the backend analytics endpoints, rendering real-time UI components, charts, and visualizations via Framer Motion and Tailwind.

2. **Backend API (Node.js / Express)**
   - **API Controller:** Acts as the central nervous system, handling RESTful endpoints for telemetry streaming (`/api/stream-event`), analytics requests (`/api/classroom-analytics`), and face tracking (`/api/enroll-face`, `/api/recognize-attendance`).
   - **In-Memory Datastore:** Provides a volatile, ultra-high-speed event queue mimicking a BigQuery table, allowing instantaneous analytics aggregation across active classroom sessions.
   - **AI Integrator:** Secures and proxies all requests to Google's Gemini API so no sensitive keys are ever exposed to the client. Safely handles AI quotas and fallbacks.

3. **Google Gemini Services (GenAI)**
   - **Gemini Vision (3.5-Flash):** Receives base64-encoded webcam frames alongside enrolled student face references, using multimodal capabilities to perform facial identification and engagement scoring simultaneously.
   - **Pedagogical Coach:** Analyzes complex JSON aggregates of the classroom state and returns formatted markdown advice for the teacher.

### Data Flow Example (Face Recognition)
*   **Capture:** The React frontend captures a camera frame upon clicking "Take AI Attendance".
*   **Transfer:** The base64 frame is securely POSTed to `/api/recognize-attendance`.
*   **Inference:** The Node backend merges the live frame with stored reference photos and prompts the Gemini Vision API to identify the student and rate their engagement.
*   **Mutate State:** The event is logged in the backend's in-memory storage array.
*   **Sync:** The frontend is notified of success, fetches the latest `/api/classroom-analytics` payload, and visually updates the dashboard charts in real-time.
