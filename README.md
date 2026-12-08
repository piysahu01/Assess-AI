# Assess.AI

Assess.AI is an AI-powered interview practice platform that helps users practise technical interviews through a real-time voice-based interview experience and receive an assessment of their responses.

## Features

- Real-time voice interview experience
- AI-led interview questions and follow-up interaction
- Interview session management
- Response assessment and interview results
- Question data managed through the backend
- Web-based interface for starting and reviewing interviews

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 15, React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB |
| Cache / Session Support | Redis |
| Voice and Real-time Communication | LiveKit |
| Speech Services | Deepgram, ElevenLabs |
| AI Agent | Python, LiveKit Agents |

## Project Structure

```text
Assess-AI/
├── agent/       # Python LiveKit voice agent
├── backend/     # Express and TypeScript API
├── frontend/    # Next.js application
├── .gitignore
├── README.md
├── start.bat
├── stop.bat
└── install.bat
```

## Prerequisites

Install the following before running the project:

- Node.js and npm
- Python 3.12 or a compatible version
- MongoDB
- Redis
- Git

You will also need the service credentials required by your configured AI and speech providers.

## Environment Configuration

Create local environment files using the supplied examples:

- `backend/.env.example` → `backend/.env`
- `frontend/.env.example` → `frontend/.env.local`
- `agent/.env.example` → `agent/.env`

Fill in the required values in each local file.

**Do not commit `.env` files or publish API keys, tokens, or passwords.**

## Installation

Open a terminal in the project root and install each component's dependencies.

### Backend

```powershell
cd backend
npm install
```

### Frontend

```powershell
cd ..\frontend
npm install
```

### Python Agent

```powershell
cd ..\agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Running the Project

Run each component in a separate terminal.

### 1. Start the Backend

```powershell
cd backend
npm run dev
```

If your backend scripts differ, check `backend/package.json` for the available development command.

### 2. Start the Frontend

```powershell
cd frontend
npm run dev
```

The Next.js application is typically available at:

`http://localhost:3000`

### 3. Start the Voice Agent

```powershell
cd agent
.\.venv\Scripts\Activate.ps1
python agent.py dev
```

The backend, database services, frontend, and voice agent must be configured and running for the complete interview flow.

## Build the Backend

```powershell
cd backend
npm run build
```

## Notes

- Keep credentials in local environment files; never add them to Git.
- Use the `.env.example` files as templates and keep them free of real secrets.
- Check the individual `README.md` files inside `backend/` and `agent/` for component-specific details.
- Available scripts may vary; `package.json` is the source of truth for backend and frontend commands.

## Repository

GitHub: https://github.com/piysahu01/Assess-AI