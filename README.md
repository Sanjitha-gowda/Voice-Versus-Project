# 🎙️ Voice-Versus – Real AI Debate Companion and Performance Analyser

**Practice. Debate. Improve.**

Voice-Versus is an AI-powered debate platform designed to help users improve their argumentation, reasoning and communication skills through interactive debates and structured performance feedback.

The platform provides two modes: **Human vs AI**, where users debate against an AI-powered opponent, and **Human vs Human**, where two participants debate in real time with an AI judge evaluating their performance.

## ✨ Key Features

### 🤖 1. Human vs AI Debate
- Debate against an AI opponent that argues the opposite side of your position.
- Choose a debate topic, difficulty level and stance (FOR or AGAINST).
- Receive context-aware counterarguments based on the ongoing debate.
- Get turn-by-turn AI coaching and performance feedback.
- Hear AI responses through speech synthesis.

### 👥 2. Human vs Human Debate
- Find and challenge another participant.
- Select common debate topics.
- Automatically assign FOR and AGAINST positions.
- Participate in live debates using WebRTC audio and video communication.
- Receive independent AI-generated performance reports for both participants.
- Identify the winner based on argument quality rather than speaking duration.

### 📊 3. AI-Powered Performance Evaluation

Both debate modes evaluate performance using seven criteria:

- Overall Score
- Argument Quality
- Evidence Use
- Rebuttal Strength
- Topic Relevance
- Logic and Reasoning
- Clarity

The platform also provides:
- Argument strengths and weaknesses.
- Actionable improvement suggestions.
- Coaching feedback.
- Logical fallacy detection.
- Individual performance reports.

### 👁️ 4. Real-Time Visual Analysis
During Human vs AI debates, browser-based computer vision analyses visual and behavioural indicators, including:
- Face visibility
- Facial expression
- Movement and stability
- Presentation-related indicators

These indicators are intended to support self-observation and are not validated psychological or emotional measurements.

### 🎤 5. Speech Recognition
- Converts spoken arguments into text using Deepgram Nova-2.
- Processes transcribed arguments for AI responses and evaluation.
- Supports spoken interaction instead of requiring users to type their arguments.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript |
| Backend | Python, FastAPI |
| Database | MySQL, SQLAlchemy |
| AI / LLM | Groq API, GPT-OSS models |
| Speech Recognition | Deepgram Nova-2 |
| Computer Vision | MediaPipe, face-api.js |
| Real-Time Communication | WebRTC |
| Authentication | JWT, bcrypt |
| Audio Output | Web Speech API |
| API Communication | REST APIs |

## 🏗️ System Architecture

```text
                   VOICE-VERSUS
                         |
              User Authentication
                         |
                  Select Mode
                  /         \
                 /           \
          Human vs AI     Human vs Human
               |                |
        Select Topic       Find Opponent
        Choose Stance      Challenge / Accept
               |                |
        Record Speech      Select Common Topic
               |                |
        Deepgram STT       WebRTC Connection
               |                |
        AI Opponent        Live Debate
               |                |
        Counterargument   Deepgram STT
               |                |
        AI Debate Coach    AI Debate Judge
               |                |
        Visual Analysis    Individual Evaluation
               |                |
        Performance Report / Feedback
                         |
                    Final Report
```

## ⚙️ How It Works

### Human vs AI Workflow
1. The user selects a debate topic, difficulty and position.
2. The browser records the user's spoken argument.
3. The audio is sent to the FastAPI backend.
4. Deepgram Nova-2 transcribes the speech.
5. The AI opponent generates a counterargument using the debate context.
6. A separate AI coaching request evaluates the user's argument.
7. The frontend displays feedback and speaks the AI response.
8. At the end of the debate, a performance report is generated and saved.

### Human vs Human Workflow
1. A participant becomes available and another participant sends a challenge.
2. Both participants select their preferred topics.
3. The system selects a common topic and assigns opposing positions.
4. A shared debate room is created.
5. WebRTC establishes real-time audio and video communication.
6. Each participant's speech is transcribed separately.
7. The AI judge evaluates both participants independently.
8. Individual reports and the debate outcome are generated.

## 🧠 AI Evaluation

Voice-Versus uses prompt-based evaluation to assess arguments and provide structured feedback.

The AI opponent is instructed to:
- Maintain its assigned position.
- Respond to the user's actual arguments.
- Stay relevant to the selected topic.
- Generate clear and logical counterarguments.

The AI coach and judge use structured evaluation instructions to generate scores, feedback, strengths and improvement suggestions.

## 🔐 Authentication and Privacy

- User authentication uses JSON Web Tokens (JWT).
- Passwords are stored using bcrypt hashing.
- Human vs AI facial analysis is performed locally in the browser; raw camera frames are not uploaded by the facial-analysis component.
- Human vs Human video is transmitted peer-to-peer using WebRTC.
- Audio is separately uploaded for speech transcription.

**Note:** The current prototype has security limitations, including incomplete JWT enforcement across multiplayer routes and the absence of a TURN relay. It is intended as a development prototype rather than a production-ready deployment.

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Node.js and npm
- MySQL
- Groq API key
- Deepgram API key

### 1. Clone the Repository

```bash
git clone https://github.com/Yamuna-Bai/Voice-Versus.git
cd Voice-Versus
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables for:
- MySQL database connection
- Groq API key and model configuration
- Deepgram API key
- JWT secret key

Start the FastAPI server using the application entry point configured in your project:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

**Configuration note:** Check the repository's existing folder structure, application entry point, environment-variable names and frontend scripts before running these commands.

## 📁 Project Structure

```text
Voice-Versus/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── database/
│   ├── main.py
│   └── requirements.txt
│
└── README.md
```

*The structure above is illustrative; refer to the repository for the exact directory and file names.*

## 🧪 Evaluation

The prototype was functionally tested across both debate modes.

- Five saved Human vs AI reports were examined.
- Human vs Human trials involved six participants.
- Functional checks covered speech transcription, AI counterarguments, coaching feedback, visual indicators, participant matching, WebRTC communication and individual report generation.

The evaluation focuses on functional integration. It does not establish measurable improvements in debating skills or statistically significant learning outcomes.

## 🔮 Future Enhancements

- Add JWT authentication and authorization to all multiplayer endpoints.
- Introduce TURN relay support for improved WebRTC connectivity.
- Persist multiplayer rooms and debate history in the database.
- Improve speech-recognition robustness across accents and noisy environments.
- Validate visual indicators against appropriate human assessments.
- Conduct larger user studies to evaluate learning outcomes.
- Add detailed debate analytics and performance tracking over time.

## 👩‍💻 Contributors

- **Yamuna Bai S**
- **Srujana M**
- **Sanjitha Gowda L**



## 📄 License

Add an appropriate open-source license before distributing or accepting contributions to this repository.
