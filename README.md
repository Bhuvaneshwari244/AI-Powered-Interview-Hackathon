# 🤖 AI-Powered Mock Interview Platform

![Hackathon](https://img.shields.io/badge/Hackathon-Hack2Hire-blueviolet)
![Project](https://img.shields.io/badge/Project-AI%20Mock%20Interview-blue)
![Frontend](https://img.shields.io/badge/Frontend-Next.js%20%7C%20React-black)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-green)
![Language](https://img.shields.io/badge/Language-TypeScript-blue)
![Status](https://img.shields.io/badge/Development-Hackathon%20Project-orange)

An AI-powered mock interview platform developed for the **Hack2Hire: AI-Powered Interview Hackathon**. The project aims to simulate technical interview environments by combining candidate profile analysis, AI-generated interview questions, timed interview sessions, answer evaluation, and personalized performance feedback.

The platform is designed to help candidates practice interviews based on their resumes and target job descriptions while identifying strengths and areas that need improvement.

---

## 📌 Project Overview

Preparing for technical interviews requires more than memorizing concepts. Candidates need opportunities to practice relevant questions, manage interview time, communicate their answers clearly, and understand their performance.

This project proposes an intelligent mock interview environment that uses Artificial Intelligence to make interview preparation more structured and personalized.

The platform is designed around the following workflow:

1. Candidate registration and authentication.
2. Resume and job description submission.
3. Extraction of skills, experience, and relevant requirements.
4. Generation of personalized interview questions.
5. Timed question-and-answer sessions.
6. Evaluation of candidate responses.
7. Generation of performance and readiness reports.
8. Tracking progress across multiple practice sessions.

## 🎯 Project Objectives

- Build an AI-assisted interview preparation platform.
- Generate questions relevant to a candidate's skills and target job role.
- Support technical, conceptual, behavioral, and scenario-based questions.
- Introduce adaptive question difficulty.
- Evaluate answers using multiple assessment dimensions.
- Provide actionable feedback and performance insights.
- Create a structured environment for repeated interview practice.

## ✨ Key Features and Planned Capabilities

### 1. Resume and Job Description Analysis

The proposed document-analysis workflow extracts relevant information from candidate resumes and job descriptions.

It is intended to identify:

- Technical skills
- Educational background
- Professional experience
- Projects and relevant achievements
- Required skills from job descriptions
- Potential skill gaps

**Concepts involved:** Document parsing, text extraction, Natural Language Processing (NLP), information extraction, and AI-assisted analysis.

### 2. AI-Powered Interview Question Generation

The platform is designed to generate questions based on the candidate's profile and target job description.

Question categories include:

- Technical questions
- Conceptual questions
- Behavioral questions
- Scenario-based questions

**Concepts involved:** Large Language Models (LLMs), prompt engineering, contextual question generation, and skill-based question selection.

### 3. Dynamic Difficulty Adjustment

The intended question-generation workflow adapts question difficulty according to candidate performance.

For example:

- Basic questions help evaluate foundational knowledge.
- Intermediate questions test practical understanding.
- Advanced questions assess deeper technical knowledge and problem-solving.

### 4. Timed Interview Sessions

The platform is designed to provide a structured interview experience with time constraints.

Planned capabilities include:

- Interview session management
- Question timers
- Response submission
- Automatic submission when time expires
- Session termination and progress tracking

### 5. Multi-Dimensional Answer Evaluation

Candidate responses are intended to be evaluated using multiple dimensions:

| Evaluation Dimension | Purpose |
|---|---|
| Accuracy | Checks correctness of the response |
| Clarity | Evaluates how clearly the candidate communicates |
| Depth | Measures the level of explanation |
| Relevance | Checks whether the response addresses the question |
| Time Efficiency | Considers how effectively the candidate uses the available time |

### 6. Performance and Readiness Reports

The planned reporting module provides insights into candidate performance, including:

- Overall performance
- Strengths and weaknesses
- Question-wise feedback
- Areas requiring improvement
- Interview readiness insights
- Recommendations for further practice

### 7. Performance Trend Analysis

The proposed analytics functionality tracks performance across multiple interview sessions to help candidates understand their improvement over time.

### 8. Authentication

The project includes an authentication foundation for candidate registration and login.

The implementation documentation records registration, login, JWT token generation and verification, password hashing, and authentication middleware among the completed foundation tasks.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js 13 | React-based frontend framework |
| React | Component-based user interface |
| TypeScript | Type-safe JavaScript development |
| Tailwind CSS | Responsive UI styling |
| React Query | Server-state and API data management |
| Monaco Editor | Code-editor interface |
| Recharts | Data visualization and charts |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend API framework |
| TypeScript | Type-safe backend development |
| Socket.IO | Real-time communication |
| JWT | Authentication and token-based authorization |
| bcrypt | Password hashing |

### Database and Infrastructure

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| Redis | Caching and session-state management |
| Docker | Containerized services |
| Docker Compose | Multi-service development environment |

### AI and Document Processing

| Technology | Purpose |
|---|---|
| OpenAI GPT-4 | AI integration specified in the project overview |
| Large Language Models | Intended question generation and response evaluation |
| NLP | Text understanding and information extraction |
| PDF parsing | Intended resume text extraction |
| DOCX parsing | Intended Word-document text extraction |

---

## 🧠 Important Concepts Explained

### Artificial Intelligence

Artificial Intelligence (AI) is a field of computer science focused on creating systems that perform tasks that typically require human intelligence, such as understanding language, recognizing patterns, and generating responses.

**Application in this project:** Supporting personalized interview questions and automated feedback.

### Large Language Models (LLMs)

Large Language Models are AI models trained on large amounts of text to understand and generate natural language.

**Application in this project:** Generating interview questions and assisting with response evaluation.

### Natural Language Processing (NLP)

NLP enables computers to process, understand, and analyze human language.

**Application in this project:** Extracting skills and relevant information from resumes and job descriptions.

### Prompt Engineering

Prompt engineering is the process of designing clear instructions and contextual inputs for an AI model.

**Application in this project:** Providing the candidate's skills, job requirements, question category, and difficulty level as context for question generation.

### REST API

A REST API allows frontend and backend applications to communicate using HTTP methods.

Common methods include:

- `GET` – Retrieve information.
- `POST` – Submit or create information.
- `PUT` – Update information.
- `DELETE` – Remove information.

### JWT Authentication

JSON Web Tokens (JWT) are used to securely represent authenticated user information between a client and server.

**Application in this project:** Supporting authenticated candidate sessions.

### WebSockets and Socket.IO

WebSockets support two-way communication between a client and server without repeatedly establishing new HTTP requests.

**Application in this project:** Supporting the planned real-time interview updates, timers, and session events.

### Redis Caching

Redis is an in-memory data store commonly used for caching and fast access to frequently used data.

**Application in this project:** Intended for session-state management and caching.

### PostgreSQL

PostgreSQL is an open-source relational database management system.

**Application in this project:** Storing structured information such as candidates, interview sessions, questions, performance metrics, and readiness reports.

---

## 🏗️ Project Architecture

The project follows a frontend-and-backend architecture.

```text
                 CANDIDATE
                     |
                     v
             NEXT.JS FRONTEND
                     |
                     v
              EXPRESS API
                     |
          +----------+----------+
          |          |          |
          v          v          v
      PostgreSQL   Redis    AI Services
          |          |          |
          +----------+----------+
                     |
                     v
             INTERVIEW WORKFLOW
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Questions  Evaluation  Reports
          |          |          |
          +----------+----------+
                     |
                     v
             PERFORMANCE INSIGHTS
```

*This diagram represents the intended application architecture, not a claim that every integration is currently operational.*

## 📂 Repository Structure

```text
AI-Powered-Interview-Hackathon/
│
├── backend/
│   └── Backend API and service implementation
│
├── frontend/
│   └── Next.js frontend application
│
├── .husky/
├── .kiro/
│
├── .env.example
├── .eslintrc.json
├── .gitignore
├── .lintstagedrc.json
├── .prettierignore
├── .prettierrc
│
├── ai-backend.js
├── mock-backend.js
├── smart-backend.js
│
├── docker-compose.yml
├── package.json
├── package-lock.json
│
├── CURRENT_STATUS.md
├── IMPLEMENTATION_STATUS.md
├── GEMINI_SETUP.md
├── QUICK_START.md
├── SETUP.md
├── SETUP_INSTRUCTIONS.md
├── LINKEDIN_POST.md
│
└── README.md
```

The repository also contains the hackathon problem statement and project screenshots.

## 🚀 Getting Started

### Prerequisites

Install the following tools before setting up the complete development environment:

- Node.js 18 or later
- npm
- Docker Desktop and Docker Compose
- PostgreSQL
- Redis-compatible service
- OpenAI API key for the documented AI integration

### 1. Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/AI-Powered-Interview-Hackathon.git
```

```bash
cd AI-Powered-Interview-Hackathon
```

### 2. Install Dependencies

```bash
npm install
```

If the frontend and backend maintain separate dependencies, install them from their respective directories as described in their package configurations.

### 3. Configure Environment Variables

Create a local environment file from the example:

```bash
cp .env.example .env
```

Configure the required values in `.env`.

Example variable names documented by the project:

```env
DATABASE_URL=your_postgresql_connection_string
REDIS_URL=your_redis_connection_string
OPENAI_API_KEY=your_openai_api_key
JWT_SECRET=your_secure_jwt_secret
```

Replace the example values with your own credentials. Never commit real API keys, passwords, or secrets to GitHub.

### 4. Start Supporting Services

```bash
npm run docker:up
```

### 5. Run Database Migrations

```bash
npm run migrate
```

### 6. Start Development Servers

```bash
npm run dev
```

The original project setup documentation lists these development addresses:

| Service | Address |
|---|---|
| Frontend | `http://localhost:3000` |
| Backend API | `http://localhost:3001` |
| Backend Health Check | `http://localhost:3001/health` |

**Setup note:** The repository's status documentation also describes a temporary mock-backend configuration with a frontend running on port `3002`. The actual port and available functionality depend on which backend and frontend scripts you run. Follow `QUICK_START.md` and `SETUP_INSTRUCTIONS.md` for the corresponding setup.

---

## 📡 API Overview

The existing README documents the following planned API routes.

| Module | HTTP Method | Endpoint | Purpose |
|---|---|---|---|
| Authentication | POST | `/api/auth/register` | Register a candidate |
| Authentication | POST | `/api/auth/login` | Authenticate a candidate |
| Documents | POST | `/api/documents/parse-resume` | Parse a resume |
| Documents | POST | `/api/documents/parse-job-description` | Parse a job description |
| Sessions | POST | `/api/sessions/create` | Create an interview session |
| Sessions | GET | `/api/sessions/:sessionId` | Retrieve session details |
| Sessions | POST | `/api/sessions/:sessionId/terminate` | Terminate a session |
| Interview | GET | `/api/sessions/:sessionId/current-question` | Retrieve the current question |
| Interview | POST | `/api/sessions/:sessionId/submit-response` | Submit an answer |
| Reports | GET | `/api/sessions/:sessionId/report` | Retrieve a readiness report |
| Reports | GET | `/api/candidates/:candidateId/trend-report` | Retrieve performance trends |

*These endpoints are documented in the project overview; their availability should be checked against the current backend implementation.*

## 🔄 Real-Time Communication

The project documentation describes Socket.IO events for the intended real-time interview workflow.

### Client to Server

| Event | Purpose |
|---|---|
| `session.join` | Join an interview session |
| `response.submit` | Submit a candidate response |
| `heartbeat` | Maintain connection activity |

### Server to Client

| Event | Purpose |
|---|---|
| `session.connected` | Confirm session connection |
| `question.new` | Notify the client about a new question |
| `evaluation.complete` | Notify the client that evaluation is complete |
| `session.terminated` | Notify the client that the session has ended |
| `timer.update` | Update the remaining interview time |

---

## 📊 Implementation Status

The repository includes separate status documents. The following distinction is important when describing the project.

### Foundation documented as completed

- Monorepo structure for frontend and backend.
- TypeScript configuration.
- ESLint and Prettier configuration.
- Express server and health-check foundation.
- Next.js application foundation.
- Database schema and migration foundation.
- Authentication endpoints and JWT-related implementation.
- Docker Compose configuration.

### Working functionality recorded in the current-status document

- Candidate registration using the mock backend.
- Candidate login.
- JWT token generation.
- Basic dashboard.
- Responsive frontend interface using Tailwind CSS.

### Integrations and features requiring further setup or implementation

- Persistent PostgreSQL and Redis services.
- OpenAI API integration.
- Resume and job-description parsing.
- AI-powered interview question generation.
- Complete real-time interview sessions.
- Automated response evaluation.
- Performance and readiness reports.
- Trend analysis.
- Production deployment and further security hardening.

**Note:** This status reflects the repository's published implementation documents. It should be updated whenever the codebase changes.

## 🧪 Development and Quality Tools

The project documentation includes scripts for common development activities:

```bash
npm run test
npm run lint
npm run format
npm run build
```

Check the root and workspace `package.json` files for the scripts available in the current version.

## 🔐 Security Considerations

For an application that handles candidate accounts, resumes, and interview responses, security is important.

Recommended practices include:

- Store passwords using secure hashing.
- Keep API keys and secrets in environment variables.
- Validate and sanitize uploaded documents and user inputs.
- Protect private API routes with authentication middleware.
- Apply rate limiting to authentication endpoints.
- Configure CORS and security headers appropriately.
- Avoid exposing personal information in logs.
- Use secure database credentials and access permissions.

## 🎓 Learning Outcomes

Working on this hackathon project provides practical exposure to:

- Full Stack Web Development.
- React and Next.js application architecture.
- Node.js and Express API development.
- TypeScript-based development.
- REST API design.
- Authentication and authorization concepts.
- PostgreSQL database design.
- Redis caching and session management.
- Docker-based development environments.
- Real-time communication using Socket.IO.
- AI and LLM integration concepts.
- NLP and document processing.
- AI-assisted evaluation and feedback workflows.
- Collaborative software development and project documentation.

## 🔮 Future Enhancements

Potential improvements for the platform include:

- Complete the AI-powered interview workflow.
- Integrate persistent PostgreSQL and Redis services.
- Add resume and job-description parsing.
- Implement adaptive question generation.
- Add coding-based interview exercises.
- Improve response evaluation and feedback quality.
- Build detailed performance dashboards.
- Add interview history and progress comparisons.
- Strengthen application security.
- Deploy the complete application to a production environment.

## 🏆 Hackathon Information

- **Event:** Hack2Hire – AI-Powered Interview Hackathon
- **Project:** AI-Powered Mock Interview Platform
- **Focus:** Artificial Intelligence, Full Stack Development, and Interview Preparation
- **Submission:** Public GitHub repository and project demonstration

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

GitHub: [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

## 📜 License

This repository specifies the MIT License.

---

⭐ If you find this project interesting, feel free to explore the repository and follow its development.
