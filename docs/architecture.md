# 🏗️ System Architecture
## Project: ClassMaster by DataTechx

## 1. High-Level Overview
ClassMaster follows a decoupled **Client-Server Architecture**. The frontend (React) and backend (Python) communicate exclusively via a RESTful API using JSON. This separation allows the frontend to be easily swapped or upgraded without touching the backend logic.

## 2. Tech Stack
*   **Frontend (Client):** React.js (built with Vite) for a lightweight, fast UI. TailwindCSS or custom CSS for styling.
*   **Backend (Server):** Python with FastAPI. Chosen for its high performance, automatic API documentation (Swagger UI), and low memory footprint (perfect for 4GB RAM laptops).
*   **Database:** PostgreSQL (for production/cloud) and SQLite (for local/offline development). We will use SQLAlchemy as our ORM to switch between them easily.

## 3. Data Flow & Offline Strategy
1.  **Online Mode:** The React frontend makes HTTP requests (GET, POST, PUT, DELETE) to the FastAPI backend. The backend validates the request, checks the user's role (RBAC), and queries the database.
2.  **Offline/PWA Mode:** For areas with poor internet, the React app will cache critical data (like the current grading period's scores) in the browser's `IndexedDB`. When the connection is restored, it syncs with the Python backend.

## 4. Security Architecture
*   **Authentication:** JWT (JSON Web Tokens). When a user logs in, the server issues a token. The frontend stores this token and sends it in the header of every subsequent request.
*   **Authorization (RBAC):** Middleware in FastAPI will intercept every request to check if the user's role (Principal, Sponsor, Teacher) has permission to perform the action.
*   **Data Integrity:** Passwords are hashed using `bcrypt`. Sensitive actions (like approving grades) are logged in an audit trail.

## 5. Deployment Strategy
*   **Development:** Run React on `localhost:5173` and FastAPI on `localhost:8000`.
*   **Production:** The React app will be built into static files and served via Nginx or Vercel. The FastAPI backend will be hosted on a lightweight cloud provider (like Render or Railway).