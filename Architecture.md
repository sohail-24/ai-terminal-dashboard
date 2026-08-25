# Architecture

This document describes the architecture of the AI Terminal Dashboard, based strictly on the current repository implementation.

## 1. System Overview

The application is a web-based terminal dashboard. Its primary purpose is to provide a browser-based interface to a real terminal session running on the backend server. It solves the problem of needing to interact with a server's shell environment remotely via a web browser.

The high-level architecture consists of a simple two-tier system:
1.  **Frontend:** A static HTML page utilizing a terminal emulator library to render the terminal interface and capture user input.
2.  **Backend:** A Python web server that serves the frontend, manages WebSocket connections, and forks a pseudo-terminal (PTY) to run a bash shell, bridging the communication between the shell and the frontend.

## 2. Technology Stack

The project relies on the following actual technologies found in the repository:

*   **Languages:** Python (Backend), HTML, CSS, JavaScript (Frontend).
*   **Frontend Framework:** Vanilla HTML/JS (no heavy framework like React or Vue is used).
*   **Backend Framework:** FastAPI.
*   **Terminal Libraries:** `xterm.js` (Frontend terminal emulator), `pty` module in Python (Backend pseudo-terminal management).
*   **AI/LLM Integrations:** **None.** Despite the project name, there is no AI integration, LLM, or chat functionality implemented in the codebase.
*   **Infrastructure/Runtime tools:** Uvicorn (ASGI web server for FastAPI).
*   **Communication:** WebSockets for real-time bi-directional communication.

## 3. Repository Structure

*   `backend/main.py`: The entry point for the backend server. It defines the FastAPI application, serves the frontend HTML, and handles the WebSocket endpoint for terminal communication, including PTY management.
*   `frontend/index.html`: The single-page frontend application. It contains the UI layout, initializes the `xterm.js` terminal, and establishes the WebSocket connection to the backend.
*   `README.md`: Basic instructions for running the application.

## 4. Application Architecture

The system interacts primarily through a real-time WebSocket connection.

*   **UI/Frontend Layer:** `index.html` uses `xterm.js` to draw the terminal UI. It captures keystrokes and sends them as JSON payloads over a WebSocket. It also receives text over the WebSocket and writes it to the terminal display.
*   **Backend/Services Layer:** The FastAPI server in `main.py` handles the WebSocket connection.
*   **Terminal Execution Layer:** When a WebSocket connects, the backend uses Python's `pty.fork()` to create a new pseudo-terminal and execute `/bin/bash` in the child process. The parent process interacts with this PTY file descriptor.
*   **AI/Chat Layer:** **Not implemented.**
*   **API Layer:** Consists of a single HTTP GET endpoint (`/`) to serve the HTML file, and a single WebSocket endpoint (`/ws`) for the terminal session.

```mermaid
graph TD
    A[Browser / xterm.js] <-->|WebSocket JSON / Raw Text| B(FastAPI Backend /ws)
    B <-->|File Descriptor Read/Write| C[Pseudo-Terminal pty]
    C <-->|I/O| D[/bin/bash Process]
    E[Browser] -->|HTTP GET /| F(FastAPI Backend /)
    F -->|Serve| G[frontend/index.html]
```

## 5. Runtime Flow

1.  **Application Starts:** The Uvicorn server starts, loading the FastAPI app from `backend/main.py`.
2.  **User Interacts with Dashboard:** The user navigates to `http://127.0.0.1:8000` in their browser. The backend serves `frontend/index.html`.
3.  **Terminal Session Creation:** The frontend JavaScript establishes a WebSocket connection to `ws://127.0.0.1:8000/ws`. The backend accepts the connection, forks a new PTY, and starts a `/bin/bash` process. An asynchronous task is started to continuously read non-blocking from the PTY file descriptor.
4.  **Command Execution (Input):** The user types in the `xterm.js` terminal. The keystrokes are captured and sent over the WebSocket as a JSON payload: `{"action": "input", "data": "..."}`. The backend receives this, parses the JSON, and writes the `data` string directly to the PTY file descriptor.
5.  **Output Flow (Streaming):** The `/bin/bash` process executes the command and writes output to the PTY. The backend's asynchronous reading task detects data on the PTY file descriptor, reads it, and sends it back over the WebSocket as a JSON payload: `{"type": "output", "message": "..."}`. The frontend `xterm.js` instance receives this and renders the text.
6.  **Stop Command:** If the user clicks the "Stop" button in the UI, a `{"action": "stop"}` JSON payload is sent. The backend intercepts this and sends a `SIGINT` signal (Ctrl+C equivalent) to the bash process's PID.
7.  **AI/Chat Request:** **Not implemented.**
8.  **Errors:** If the shell process cannot be found when stopping, an error message is sent to the frontend. If the WebSocket disconnects, the backend cancels the reading task and attempts to send a `SIGKILL` to the bash process to clean it up.

## 6. Terminal Architecture

*   **Session Creation:** Terminal sessions are created per WebSocket connection. A new PTY and bash process are spawned for every connection.
*   **Execution Mechanism:** Uses Python's built-in `pty.fork()` to create a pseudo-terminal. This provides a true terminal environment (unlike simple `subprocess.Popen`), allowing for interactive programs (like `vim` or `nano`) to function correctly, provided the terminal sizing (which is currently not implemented) is handled. The child process executes `/bin/bash` directly via `os.execvp`.
*   **Input/Output Flow:** Input from the web socket is written to the master file descriptor of the PTY. Output is read from the same master file descriptor asynchronously using `asyncio.sleep` polling and non-blocking I/O (`os.O_NONBLOCK`).
*   **Session Lifecycle:** Tied to the WebSocket connection. When the WebSocket disconnects, the backend actively kills (`SIGKILL`) the associated bash process.
*   **Security Boundaries:** There are **no security boundaries** implemented. The bash process runs with the exact same user privileges as the backend Python process. Anyone who can access the web interface has full shell access to the host machine.
*   **Limitations:** Window resizing (SIGWINCH) is not implemented, so complex interactive terminal applications might not render correctly if the browser window size doesn't match the default PTY size.

## 7. AI Architecture

**There is currently no AI architecture implemented in this repository.**

*   AI provider(s): None.
*   Request flow: None.
*   Model configuration: None.
*   Context handling: None.
*   Prompt handling: None.

The `README.md` mentions running `ollama launch claude --model qwen3.5`, but there is no code in the repository that interacts with Ollama, Claude, or any other AI service.

## 8. Communication and Data Flow

Communication strictly happens via WebSockets after the initial page load.

```mermaid
sequenceDiagram
    participant Frontend as Browser (xterm.js)
    participant Backend as FastAPI (main.py)
    participant PTY as bash process

    Frontend->>Backend: HTTP GET /
    Backend-->>Frontend: Returns index.html

    Frontend->>Backend: WebSocket Connection to /ws
    Backend->>PTY: pty.fork() -> execvp('/bin/bash')
    Backend-->>Frontend: Connection Accepted

    loop PTY Output Reading (Async Task)
        PTY-->>Backend: Data available on FD
        Backend->>Frontend: WS Message: {"type": "output", "message": "..."}
    end

    Frontend->>Backend: WS Message: {"action": "input", "data": "ls -la\r"}
    Backend->>PTY: os.write(fd, "ls -la\r")

    Frontend->>Backend: WS Message: {"action": "stop"} (Stop Button Clicked)
    Backend->>PTY: os.kill(pid, signal.SIGINT)
    Backend->>Frontend: WS Message: {"type": "system", "message": "[STOPPED BY USER]"}
```

## 9. Configuration and Environment

*   **Environment Variables:** None are used or required by the codebase.
*   **Configuration Files:** None exist.
*   **Development vs Production:** There is no distinction. The application runs with a hardcoded absolute path logic that expects to be run from inside the `backend` directory, serving the frontend from `../frontend/index.html`. It binds hardcoded to `127.0.0.1:8000`.

## 10. Current Architectural Limitations

The repository contains several significant limitations and technical debt:

*   **Complete lack of AI features:** Despite the naming, no AI functionality exists in the code.
*   **Severe Security Risks:**
    *   No Authentication or Authorization.
    *   Remote Code Execution by design: It exposes a shell running as the server's user to the web without any sandboxing or security boundaries.
*   **Hardcoded Configuration:** The WebSocket URL in `frontend/index.html` is hardcoded to `ws://127.0.0.1:8000/ws`. It will not work if accessed from another machine on the network without modifying the source code.
*   **Incomplete Terminal Features:**
    *   Missing terminal resizing logic. Changing the browser window size will not notify the PTY, leading to display issues in interactive programs.
    *   Basic polling loop (`await asyncio.sleep(0.02)`) for reading PTY data is inefficient compared to proper async event loop integration with file descriptors.
*   **Pathing Issues:** The backend strictly assumes it is being run from the `backend/` directory due to the relative path `../frontend/index.html` resolution.

## 11. Architecture Principles

The implemented project follows these principles:

*   **Client-Server Model:** A distinct separation between the browser-based UI and the server-side logic managing the host system resources.
*   **Event-Driven Communication:** Utilizing WebSockets for real-time, bi-directional message passing between client and server.
*   **Minimalist Implementation:** Uses vanilla tools and standard libraries where possible (e.g., standard Python `pty`, vanilla JS) rather than heavy frameworks, focusing solely on the core functionality of exposing a shell.