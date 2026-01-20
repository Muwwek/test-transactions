# Test Transactions Project

This project consists of a React/Next.js frontend and a Node.js/Express backend, configured to run concurrently.

## Prerequisites

- [Node.js](https://nodejs.org/) (installed and running)

## Installation

You need to install dependencies for the root, frontend, and backend directories.

1.  **Root dependencies:**
    ```bash
    npm install
    npm install concurrently --save-dev
    ```

2.  **Frontend dependencies:**
    ```bash
    cd frontend
    npx create-next-app frontend --src-dir --ts
    npm install
    cd ..
    ```

3.  **Backend dependencies:**
    ```bash
    cd backend
    npm init -y
    npm install express cors
    cd ..
    ```

## Running the Application

To start both the frontend and backend servers concurrently, run the following command from the root directory:

```bash
npm run dev
```

This will launch:
-   **Frontend:** [http://localhost:3000](http://localhost:3000) (or the port configured by Next.js)
-   **Backend:** Running on the configured port (check `backend/server.js` or console output).
