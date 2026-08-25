# AI Terminal Dashboard Documentation

This documentation provides a developer-friendly overview of the AI Terminal Dashboard project based on the current state of the repository.

## 1. Project Introduction

The AI Terminal Dashboard is a web-based application that provides a real-time, interactive terminal emulator directly in your browser. It allows users to execute shell commands on the backend server through a web interface, simulating a native terminal experience.

*Note: Despite the project name, there are currently no AI features implemented in the codebase.*

## 2. Features

**Implemented Features:**
*   **Real-time Web Terminal:** Full interactive terminal rendered in the browser using `xterm.js`.
*   **PTY Integration:** Backend uses Python's `pty` module to spawn true pseudo-terminals, allowing interactive applications (like `top`, `nano`) to function.
*   **Bi-directional Communication:** Low-latency keystroke forwarding and output streaming via WebSockets.
*   **Process Management:** Ability to stop currently running commands (sends a `SIGINT` / Ctrl+C equivalent) via a dedicated UI button.

**Missing/Incomplete Features:**
*   AI integration (Chat, prompts, LLM execution).
*   Terminal resizing support.
*   Authentication and security controls.

## 3. Requirements

To run this project, you need the following installed on your host machine:

*   **Python:** Version 3.x (to run the backend).
*   **Git:** To clone the repository.
*   **Bash:** A `/bin/bash` shell must exist on the system (the application is hardcoded to execute this shell).

The following Python packages are required, though a `requirements.txt` is not provided in the repository. They must be installed manually:
*   `fastapi`
*   `uvicorn`
*   `websockets` (typically installed as a dependency of uvicorn/fastapi standard installations)

## 4. Installation

Follow these steps exactly as supported by the current repository structure and `README.md` instructions:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/sohail-24/ai-terminal-dashboard.git
    cd ai-terminal-dashboard
    ```

2.  **Create and activate a virtual environment:**
    *(Assuming you have standard python `venv` tools installed)*
    ```bash
    python -m venv venv
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    *(Note: You must install these manually as there is no requirements file)*
    ```bash
    pip install fastapi uvicorn
    ```

## 5. Running the Application

To start the application, you must run the backend server. **You must run the server from within the `backend` directory** for path resolution to work correctly.

1.  Navigate to the backend directory:
    ```bash
    cd backend
    ```

2.  Start the FastAPI server using Uvicorn:
    ```bash
    uvicorn main:app --reload
    ```

## 6. Configuration

Currently, there are **no configurable options, environment variables, or configuration files** supported by the application.

*   The server host and port are hardcoded to `127.0.0.1:8000` via standard Uvicorn defaults when run as shown above.
*   The WebSocket connection URL in the frontend is hardcoded to `ws://127.0.0.1:8000/ws`.

## 7. Using the Application

1.  Ensure the backend server is running.
2.  Open your web browser and navigate to: `http://127.0.0.1:8000`
3.  You will see a terminal interface. You can begin typing commands exactly as you would in a normal desktop terminal.
4.  **Stopping Commands:** If a command is running continuously (like `ping` or a long script), click the red **Stop** button in the top right header. This will send a termination signal to the process.
5.  **Clearing Terminal:** Click the blue **Clear** button to clear the terminal screen output.

## 8. API Documentation

The backend exposes two endpoints:

### GET `/`
*   **Purpose:** Serves the main application HTML file.
*   **Response:** Returns the contents of `frontend/index.html`.

### WebSocket `/ws`
*   **Purpose:** Handles the bi-directional terminal session.
*   **Request Format:** JSON strings.
    *   **Sending Input:** `{"action": "input", "data": "<keystrokes_or_string>"}`
    *   **Stopping Command:** `{"action": "stop"}`
*   **Response Format:** JSON strings.
    *   **Terminal Output:** `{"type": "output", "message": "<terminal_stdout_string>"}`
    *   **System Messages:** `{"type": "system", "message": "<system_info_string>"}`
    *   **Error Messages:** `{"type": "error", "message": "<error_info_string>"}`

## 9. Project Structure

A brief overview for developers:

*   **`backend/`**: Contains the Python server logic.
    *   `main.py`: The core FastAPI application. Handles routing, WebSocket management, PTY creation, and the asynchronous reading loop for terminal output.
*   **`frontend/`**: Contains the static UI assets.
    *   `index.html`: Contains the UI layout, CSS styling, and client-side JavaScript to initialize `xterm.js` and manage the WebSocket connection.
*   **`README.md`**: Basic run instructions.

## 10. Development Guide

*   **Modifying Frontend:** Edit `frontend/index.html`. Changes will require a hard refresh of your browser.
*   **Modifying Backend:** Edit `backend/main.py`. If you ran uvicorn with the `--reload` flag, the server will automatically restart upon saving changes.
*   **Testing:** There are currently no automated tests in the repository.

## 11. Troubleshooting

*   **Terminal UI loads but no prompt appears:**
    *   Check your browser's developer console (F12) for WebSocket connection errors.
    *   Ensure the backend is running and you are accessing it via `127.0.0.1`. If you access it via `localhost` or an IP address, the hardcoded WebSocket URL in `index.html` will fail to connect.
*   **Error: "Template not found" or "File not found" when loading page:**
    *   Ensure you ran the `uvicorn` command from *inside* the `backend/` directory. The application relies on relative paths (`../frontend/index.html`).

## 12. Known Limitations

*   **Security Risk:** The application provides unauthenticated root/user level shell access via a web browser. It should **never** be run on a publicly accessible network or production environment in its current state.
*   **Hardcoded URLs:** The frontend expects the backend to be strictly at `127.0.0.1:8000`.
*   **Missing Features:** No actual AI integration. No terminal resizing support.
*   **No Requirements File:** Dependency management is manual.

## 13. Future Development

*(Recommendations for future work)*

*   **Implement AI Integration:** Add backend logic to pass terminal output or user prompts to an LLM (like Claude or Ollama) to assist with command generation or explanation.
*   **Security Implementation:** Add user authentication (e.g., login screen, JWT tokens) before allowing access to the terminal endpoint.
*   **Terminal Resizing:** Implement the `xterm.js` fit addon and send terminal resize events (`SIGWINCH`) to the backend PTY so applications format correctly when the browser window is resized.
*   **Dynamic Configuration:** Update the frontend to dynamically determine the WebSocket URL based on the current `window.location`, rather than hardcoding it.
*   **Dependency Management:** Add a `requirements.txt` or `pyproject.toml` file to standardize installation.