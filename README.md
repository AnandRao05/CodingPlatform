
# Online Coding Platform

An AI-powered full-stack online coding platform designed for educational institutions to create, manage, and evaluate programming assignments. The platform enables teachers to assign coding problems and students to write, execute, and submit code in a browser-based environment.

It integrates Google Gemini AI for intelligent code analysis and uses Redis-backed BullMQ for asynchronous submission processing and concurrent code execution.

## Live Demo

- Frontend: https://coding-platform-k1xp.vercel.app
- Backend: https://rguktcodingplatform.onrender.com

## Features

### Admin Module

- Create and manage student and teacher accounts.
- Manage users and their role-based permissions.
- Control platform access through admin-managed onboarding.
- Maintain a centralized coding assignment environment.

### Teacher Module

- Create and manage coding problems.
- Create assignments and configure submission deadlines.
- Define test cases and expected outputs.
- Assign programming problems to students.
- Monitor student submissions and evaluate performance.
- View submission history and assignment scores.

### Student Module

- View assigned programming problems.
- Write code using an integrated Monaco Editor.
- Execute code with custom inputs.
- Submit solutions against predefined test cases.
- View execution results, errors, and scores.
- Access previous submissions.
- Receive AI-powered code analysis and optimization suggestions.

## AI-Powered Code Analysis

The platform integrates the Google Gemini API to provide intelligent feedback on student submissions.

AI-powered analysis includes:

- Time complexity estimation.
- Space complexity estimation.
- Code readability analysis.
- Identification of potential inefficiencies.
- Code optimization suggestions.
- Programming best practices.

Structured prompts are used to provide relevant and consistent feedback based on the submitted source code.

## Concurrent Code Execution

To handle multiple student submissions efficiently, the platform uses BullMQ and Redis for asynchronous background job processing.

- Code submission requests are added to a job queue.
- Redis acts as the storage backend for BullMQ.
- Background workers process submission jobs concurrently.
- Judge0 executes submitted code in an isolated environment.
- Execution results are evaluated against predefined test cases.
- Submission results and scores are stored in MongoDB.

This architecture helps decouple code execution from the main API request lifecycle and supports concurrent submission processing.

## Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React.js, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Authentication | JWT, bcrypt |
| Authorization | Role-Based Access Control (RBAC) |
| Code Editor | Monaco Editor |
| Code Execution | Judge0 API |
| AI Integration | Google Gemini API |
| Job Queue | BullMQ |
| Queue Backend | Redis |
| API Testing | Postman |
| Version Control | Git, GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## System Architecture

```mermaid
flowchart TD
    A[Admin / Teacher / Student] --> B[React Frontend]
    B --> C[Node.js and Express.js Backend]

    C --> D[JWT Authentication and RBAC]
    C --> E[(MongoDB Atlas)]
    C --> F[Google Gemini API]
    C --> G[BullMQ Job Queue]

    G <--> H[(Redis)]
    G --> I[Background Workers]
    I --> J[Judge0 API]
    J --> K[Test Case Evaluation]
    K --> E
```

## Code Submission Workflow

1. The student writes code using the Monaco Editor.
2. The student submits the solution to the backend.
3. The backend validates authentication and assignment access.
4. The submission is added to the BullMQ job queue.
5. A background worker retrieves and processes the submission.
6. Judge0 executes the source code against test cases.
7. The platform compares actual outputs with expected outputs.
8. Execution results and scores are stored in MongoDB.
9. The student receives the submission result.
10. Students can separately request AI-powered code analysis using the Gemini API.

## Assignment Evaluation

- Programming problems are evaluated using predefined test cases.
- Scores are calculated based on successful test case execution.
- Assignment deadlines are enforced using the submission request timestamp.
- The latest valid submission before the deadline determines the student's final score.
- Late submissions can be retained in submission history without modifying the final assignment score.

## Security

- JWT-based authentication.
- Password hashing using bcrypt.
- Role-based authorization for administrators, teachers, and students.
- Admin-controlled account creation.
- Protected REST API endpoints.
- Assignment-level access validation.
- Isolated code execution through Judge0.
- Configurable Cross-Origin Resource Sharing (CORS).
- Redis-backed submission locking to help prevent duplicate in-flight submissions.

## Supported Programming Languages

- C
- C++
- Java
- Python
- JavaScript

Programming language execution is supported through the Judge0 API.

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account or local MongoDB instance
- Redis instance
- Judge0 API credentials
- Google Gemini API key

### Clone the Repository

```bash
git clone <your-github-repository-url>
cd <repository-directory>
```

### Backend Setup

Navigate to the backend directory and install the required dependencies.

```bash
cd backend
npm install
```

Create a `.env` file and configure the required environment variables.

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
REDIS_URL=your_redis_connection_url
JUDGE0_API_KEY=your_judge0_api_key
GEMINI_API_KEY=your_gemini_api_key
FRONTEND_URL=http://localhost:5173
```

Start the backend using the script configured in `package.json`.

```bash
npm run dev
```

### Frontend Setup

Open another terminal and navigate to the frontend directory.

```bash
cd frontend
npm install
```

Create a `.env` file.

```env
VITE_API_URL=http://localhost:3000
```

Start the frontend development server.

```bash
npm run dev
```

Open the application in your browser.

```text
http://localhost:5173
```

## Engineering Highlights

- Designed a full-stack platform with three role-based access levels.
- Developed modular RESTful APIs for user management, assignments, problems, and submissions.
- Integrated an external code execution engine for isolated program evaluation.
- Implemented Redis-backed BullMQ job processing for concurrent code submissions.
- Integrated Google Gemini using structured prompts for automated code analysis.
- Designed deadline-aware scoring and submission management.
- Deployed the frontend and backend using cloud hosting platforms.

## Future Enhancements

- AI coding assistant using agentic AI frameworks.
- Context-aware coding hints.
- Detailed student performance analytics.
- Plagiarism detection.
- Real-time submission status updates using WebSockets.
- Contest and leaderboard functionality.
- Improved automated testing and monitoring.
- Docker-based containerization.
- CI/CD pipeline integration.
- Mobile application support.

## Learning Outcomes

Through this project, I gained hands-on experience in:

- Full-stack web application development.
- REST API design and integration.
- Authentication and authorization.
- Asynchronous programming and background job processing.
- Concurrent system design.
- Database modeling and management.
- LLM integration and prompt engineering.
- External API integration.
- Cloud deployment.
- Scalable backend architecture.

## Author

**Khetavath Anand Rao**

- B.Tech in Computer Science and Engineering
- Rajiv Gandhi University of Knowledge Technologies, Basar
- GitHub: https://github.com/AnandRao05
- LinkedIn: https://www.linkedin.com/in/khetavath-anand-rao-0ba2b730b/
