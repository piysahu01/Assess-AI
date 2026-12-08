# Assess.AI

Assess.AI is an AI-powered interview practice platform designed to help candidates prepare for technical interviews through real-time voice interactions and AI-based evaluation.

## Features
- AI-powered mock interviews
- Real-time voice interaction with an AI interviewer
- Interview transcripts
- Coding editor for writing and discussing solutions
- Automated interview evaluation
- Feedback on strengths and areas for improvement

## Tech Stack

**Frontend:** Next.js, React, TypeScript, Tailwind CSS

**Backend:** Node.js, Express.js, TypeScript

**AI Voice Agent:** Python, LiveKit

**Database:** MongoDB, Redis

**AI Services:** Groq, Deepgram, ElevenLabs

## Project Structure

```text
Assess-AI/
├── frontend/    # Next.js frontend
├── backend/     # Express.js backend
├── agent/       # Python LiveKit voice agent
├── README.md
└── LICENSE
```

## Getting Started

### Prerequisites
- Node.js
- Python
- MongoDB
- Redis

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/piysahu01/Assess-AI.git
cd Assess-AI
```

**2. Install backend dependencies**

```bash
cd backend
npm install
```

**3. Install frontend dependencies**

```bash
cd ../frontend
npm install
```

**4. Install Python agent dependencies**

```bash
cd ../agent
python -m venv .venv
```

Activate the virtual environment and install dependencies:

```powershell
.\.venv\Scripts\activate
pip install -r requirements.txt
```

### Environment Configuration

Create the required environment files using the provided `.env.example` templates.

Configure your MongoDB, Redis, LiveKit, Groq, Deepgram, and ElevenLabs credentials as required by each service.

Never commit API keys or environment files to GitHub.

## Running the Project

Start each service in a separate terminal.

**Backend**
```bash
cd backend
npm run seed
npm run dev
```

**Frontend**
```bash
cd frontend
npm run dev
```

**AI Voice Agent**
```bash
cd agent
python agent.py dev
```

## Local URLs

- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- Backend Health: http://localhost:5000/health

## License

This project is licensed under the MIT License.