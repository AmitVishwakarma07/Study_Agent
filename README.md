````markdown
# LearnOS — Adaptive Multi-Agent Learning System

**An AI learning operating system that understands how you think, what you forget, and how you learn best.**

## 🎯 Overview

LearnOS is an adaptive multi-agent AI learning system powered by **Google Gemini**, **MongoDB**, and **Google Cloud Agent Builder** that continuously learns about learners and evolves their learning journey in real time.

Instead of acting like a chatbot, LearnOS acts as:
- 🧑‍🏫 A tutor
- 🏋️ A coach
- 🧠 A memory system
- 📅 A study planner
- 📊 A cognitive analyst

## 🌟 Core Innovation: Living Knowledge Graph

LearnOS creates a **living knowledge graph** of the learner's brain, tracking:
- ✅ Mastered concepts
- ⚠️ Weak foundations
- 🔍 Confusion patterns
- 📉 Forgetting probability
- 🎯 Learning preferences
- 🔥 Burnout signals

The AI then adapts what to teach, when to revise, how to explain, and question difficulty in real time.

## ⚡ Key Features

### 1. Multi-Agent Architecture
- **Planner Agent**: Creates adaptive study roadmaps
- **Quiz Agent**: Generates personalized quizzes dynamically
- **Memory Agent**: Tracks mastery and forgetting via MongoDB
- **Research Agent**: Extracts concepts from PDFs, articles, transcripts
- **Socratic Agent**: Teaches through guided questioning

### 2. Confusion Detection Engine
Analyzes uncertain wording, hesitation, repeated mistakes, and confidence levels to identify conceptual gaps rather than just marking answers wrong.

### 3. Personality-Based Teaching
Adapts explanations to learner style:
- Visual learner
- Storytelling learner
- Mathematical learner
- Analogy-based learner

### 4. Adaptive Difficulty Engine
Dynamically adjusts question complexity, explanation depth, learning pace, and revision frequency based on learner state.

### 5. MongoDB Integration via MCP
- Autonomous agent queries MongoDB for learner profiles
- Reads/writes mastery scores, concept graphs, revision schedules
- Demonstrates true agent action beyond chat

### 6. Forgetting Prediction System
Predicts what concepts learners will forget and when, recommending optimal revision timing.

### 7. Burnout Detection
Detects frustration, cognitive fatigue, and declining accuracy, then adapts teaching intensity.

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **AI/Agent** | Google Gemini API, Google Cloud Agent Builder |
| **Database** | MongoDB Atlas, MongoDB Vector Search |
| **Backend** | FastAPI, Python 3.11+ |
| **Frontend** | Next.js 14+, React, TailwindCSS, React Flow |
| **Document Processing** | LangChain, PyMuPDF |
| **Deployment** | Google Cloud Run, Cloud SQL |
| **MCP Integration** | MongoDB MCP Server |

## 📁 Project Structure

```
LearnOS/
├── backend/
│   ├── main.py                 # FastAPI app entry
│   ├── agent/
│   │   ├── planner_agent.py   # Study planning agent
│   │   ├── quiz_agent.py      # Quiz generation agent
│   │   ├── memory_agent.py    # Memory tracking agent
│   │   ├── research_agent.py  # Document processing agent
│   │   └── socratic_agent.py  # Socratic questioning agent
│   ├── mcp/
│   │   └── mongodb_mcp.py     # MongoDB MCP client
│   ├── models/
│   │   ├── learner.py         # Learner profile schema
│   │   ├── concept.py         # Concept schema
│   │   └── session.py         # Learning session schema
│   ├── services/
│   │   ├── mongodb_service.py # MongoDB operations
│   │   ├── gemini_service.py  # Gemini API wrapper
│   │   └── document_service.py # PDF/document processing
│   ├── utils/
│   │   ├── confusion_detector.py
│   │   ├── burnout_detector.py
│   │   └── forgetting_predictor.py
│   ├── requirements.txt
│   ├── .env.example
│   └── config.py
├── frontend/
│   ├── app/
│   │   ├── page.tsx           # Home page
│   │   ├── dashboard/         # Learner dashboard
│   │   ├── chat/              # Chat interface
│   │   ├── knowledge-graph/   # Knowledge graph visualization
│   │   └── layout.tsx         # Root layout
│   ├── components/
│   │   ├── KnowledgeGraph.tsx
│   │   ├── QuizCard.tsx
│   │   ├── ChatInterface.tsx
│   │   └── ConceptProgress.tsx
│   ├── lib/
│   │   ├── api.ts
│   │   └── utils.ts
│   ├── styles/
│   │   └── globals.css
│   ├── package.json
│   ├── next.config.js
│   ├── tsconfig.json
│   └── tailwind.config.js
├── docs/
│   ├── ARCHITECTURE.md
│   ├── MCP_INTEGRATION.md
│   ├── API_REFERENCE.md
│   └── SETUP_GUIDE.md
├── docker-compose.yml
├── Dockerfile.backend
├── Dockerfile.frontend
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- MongoDB Atlas account
- Google Cloud Project with Gemini API enabled
- Docker (optional)

### 1. Clone Repository
```bash
git clone https://github.com/AmitVishwakarma07/Study_Agent.git
cd Study_Agent
```

### 2. Environment Setup
```bash
cp .env.example .env
# Edit .env with your credentials
```

### 3. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 4. Frontend Setup
```bash
cd ../frontend
npm install
```

### 5. Run Development Server
```bash
# From root directory
npm run dev

# Backend runs on http://localhost:8000
# Frontend runs on http://localhost:3000
```

### 6. Run with Docker
```bash
docker-compose up -d
```

## 🔌 MongoDB MCP Integration

The agent autonomously interacts with MongoDB via MCP:

1. **Query Learner Profile**: Fetch historical data and preferences
2. **Read Concept Graph**: Access prerequisite relationships
3. **Update Mastery Scores**: Write quiz results
4. **Schedule Revisions**: Autonomous scheduling based on forgetting curves
5. **Track Sessions**: Record all learning interactions

```python
# Example agent flow
async def adaptive_learning_flow(user_id: str, topic: str):
    # 1. MCP call: Get learner profile
    learner = await mongodb_mcp.query_learner(user_id)
    
    # 2. MCP call: Get concept prerequisites
    concepts = await mongodb_mcp.get_concept_graph(topic)
    
    # 3. Agent reasoning: Identify weak areas
    weak_areas = confusion_detector.analyze(learner.history)
    
    # 4. MCP call: Update revision schedule
    await mongodb_mcp.update_revision_schedule(user_id, weak_areas)
    
    # 5. Return personalized plan
    return planner_agent.create_study_plan(learner, weak_areas)
```

## 📊 API Endpoints

### Learner Management
- `POST /api/learners` - Create learner profile
- `GET /api/learners/{id}` - Get learner profile
- `PUT /api/learners/{id}` - Update learner preferences

### Learning Sessions
- `POST /api/sessions` - Start learning session
- `POST /api/sessions/{id}/answer-quiz` - Submit quiz answer
- `GET /api/sessions/{id}/progress` - Get session progress

### Agent Operations
- `POST /api/agent/generate-plan` - Generate study plan
- `POST /api/agent/generate-quiz` - Generate adaptive quiz
- `POST /api/agent/analyze-confusion` - Analyze learner confusion
- `POST /api/agent/predict-forgetting` - Predict forgetting probability

### Document Processing
- `POST /api/documents/upload` - Upload PDF/notes
- `POST /api/documents/{id}/extract-concepts` - Extract concepts

## 🎮 Demo Flow

1. **User registers** and specifies learning goal
2. **User uploads** study materials (PDF, notes, YouTube transcript)
3. **LearnOS generates**:
   - Concept knowledge graph
   - Prerequisite analysis
   - 4-week learning roadmap
4. **User starts learning**:
   - Receives adaptive quiz
   - Socratic questioning if confused
   - Real-time feedback
5. **System detects**:
   - Confusion patterns
   - Burnout signals
   - Optimal revision timing
6. **Agent adapts**:
   - Changes teaching style
   - Adjusts difficulty
   - Schedules revisions
   - Updates knowledge graph

## 🔑 Key Algorithms

### Confusion Detection
```python
# Analyzes:
- Uncertain language patterns
- Response time vs baseline
- Mistake patterns
- Explanation depth
- Confidence scores
```

### Forgetting Prediction (Spaced Repetition)
```python
# Based on:
- Ebbinghaus forgetting curve
- Learner-specific decay rates
- Concept difficulty
- Learning recency
```

### Burnout Detection
```python
# Monitors:
- Session duration trends
- Error rate progression
- Response latency
- Engagement patterns
```

## 📚 Documentation

- [Architecture Guide](./docs/ARCHITECTURE.md)
- [MCP Integration Details](./docs/MCP_INTEGRATION.md)
- [API Reference](./docs/API_REFERENCE.md)
- [Setup Guide](./docs/SETUP_GUIDE.md)

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🏆 Hackathon Info

Built for the **Google Cloud Rapid Agent Hackathon 2026** on Devpost.

**Key Features for Hackathon:**
- ✅ Multi-agent AI system (Planner, Quiz, Memory, Research, Socratic agents)
- ✅ MongoDB MCP Integration (autonomous agent-database interaction)
- ✅ Real-world problem (personalized learning)
- ✅ Gemini API integration
- ✅ Multi-step reasoning and planning
- ✅ Open-source with full documentation

## 🌐 Live Demo

[Coming Soon - Deploy URL]

## 📧 Contact

For questions or feedback, reach out to:
- GitHub: [@AmitVishwakarma07](https://github.com/AmitVishwakarma07)

---

**"An intelligent cognitive operating system for learners."**
````
