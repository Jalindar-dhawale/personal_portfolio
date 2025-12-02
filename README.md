# Portfolio Website Project Documentation

This project is a premium portfolio website built with **FastAPI** (Backend) and **React** (Frontend). It features a professional light theme, responsive design, and network accessibility.

## Prerequisites

Before you begin, ensure you have the following installed:
- **Python 3.8+**: [Download Python](https://www.python.org/downloads/)
- **Node.js 16+**: [Download Node.js](https://nodejs.org/)

---

## Project Structure

```
antigravity/
├── backend/            # FastAPI Backend
│   ├── main.py         # API Entry point
│   ├── models.py       # Data models
│   ├── data.py         # Resume data
│   └── requirements.txt
├── frontend/           # React Frontend
│   ├── src/
│   │   ├── components/ # React Components
│   │   ├── api.js      # API Utility
│   │   └── App.jsx     # Main App Component
│   └── package.json
└── README.md           # This file
```

---

## 1. Backend Setup

The backend serves the resume data via a REST API.

1.  **Navigate to the backend directory:**
    ```bash
    cd backend
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    ```

3.  **Activate the virtual environment:**
    - **Windows (PowerShell):**
        ```powershell
        .\venv\Scripts\activate
        ```
    - **Mac/Linux:**
        ```bash
        source venv/bin/activate
        ```

4.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

5.  **Run the server:**
    To make it accessible on the network, use host `0.0.0.0`:
    ```bash
    uvicorn main:app --reload --host 0.0.0.0
    ```
    The API will be available at `http://localhost:8000` (or your IP address).

---

## 2. Frontend Setup

The frontend is a React application built with Vite.

1.  **Open a new terminal and navigate to the frontend directory:**
    ```bash
    cd frontend
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:5173`.

---

## 3. Network Access

To access the project from other devices on the same Wi-Fi/Network:

1.  **Find your IP Address:**
    - **Windows:** Run `ipconfig` in terminal and look for `IPv4 Address`.
    - **Mac/Linux:** Run `ifconfig` or `ip a`.

2.  **Update Frontend Configuration:**
    - Open `frontend/src/api.js`.
    - Update `API_URL` to use your IP address:
      ```javascript
      const API_URL = 'http://YOUR_IP_ADDRESS:8000/api';
      ```

3.  **Access on Mobile/Other PC:**
    - Open a browser on the other device.
    - Go to `http://YOUR_IP_ADDRESS:5173`.

---

## 4. Customization

-   **Resume Data**: Edit `backend/data.py` to update your information.
-   **Theme**: Edit `frontend/src/index.css` to change colors and fonts.
