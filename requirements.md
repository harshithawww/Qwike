# Qwike - Requirements Document

## Project Overview
Qwike is an AI-powered learning and development assistant that helps users understand complex concepts, explain code, and generate learning workflows. The application leverages Google's Gemini AI to provide intelligent, personalized guidance for developers and learners.

## Functional Requirements

### 1. Chat Interface (Doubt Solving)
- **FR-1.1**: Users shall be able to ask technical questions through a conversational interface
- **FR-1.2**: System shall maintain conversation history for context-aware responses
- **FR-1.3**: System shall provide instant, intelligent answers to technical queries
- **FR-1.4**: Chat interface shall support markdown formatting in responses

### 2. Code Explanation
- **FR-2.1**: Users shall be able to paste code snippets for analysis
- **FR-2.2**: System shall provide detailed explanations of code functionality
- **FR-2.3**: System shall identify programming language automatically
- **FR-2.4**: Explanations shall include purpose, logic flow, and key concepts

### 3. Workflow Generation
- **FR-3.1**: Users shall be able to request learning workflows for any topic
- **FR-3.2**: System shall generate step-by-step learning roadmaps
- **FR-3.3**: Users shall be able to specify complexity level (beginner/intermediate/advanced)
- **FR-3.4**: Workflows shall be structured and actionable

### 4. Flowchart Generation
- **FR-4.1**: Users shall be able to convert code into visual flowcharts
- **FR-4.2**: System shall generate Mermaid-compatible flowchart syntax
- **FR-4.3**: Flowcharts shall accurately represent code logic and control flow
- **FR-4.4**: Generated diagrams shall be rendered visually in the interface

### 5. Repository Explanation
- **FR-5.1**: Users shall be able to provide GitHub repository URLs
- **FR-5.2**: System shall analyze repository structure and purpose
- **FR-5.3**: System shall provide comprehensive overview of codebase
- **FR-5.4**: Explanation shall include tech stack, architecture, and key components

## Non-Functional Requirements

### Performance
- **NFR-1.1**: API responses shall be delivered within 5 seconds for standard queries
- **NFR-1.2**: System shall handle concurrent requests from multiple users
- **NFR-1.3**: Frontend shall load within 2 seconds on standard connections

### Security
- **NFR-2.1**: API keys shall be stored securely in environment variables
- **NFR-2.2**: CORS shall be properly configured to prevent unauthorized access
- **NFR-2.3**: Input validation shall prevent injection attacks
- **NFR-2.4**: Sensitive data shall not be logged or exposed

### Usability
- **NFR-3.1**: Interface shall be intuitive and require no training
- **NFR-3.2**: System shall provide clear error messages
- **NFR-3.3**: UI shall be responsive across desktop and mobile devices
- **NFR-3.4**: Visual feedback shall indicate system status and processing

### Reliability
- **NFR-4.1**: System shall have 99% uptime during operational hours
- **NFR-4.2**: Health check endpoint shall monitor backend availability
- **NFR-4.3**: Graceful error handling shall prevent system crashes
- **NFR-4.4**: Failed requests shall provide meaningful feedback to users

### Maintainability
- **NFR-5.1**: Code shall follow consistent style guidelines
- **NFR-5.2**: API endpoints shall be well-documented
- **NFR-5.3**: Components shall be modular and reusable
- **NFR-5.4**: Dependencies shall be clearly specified and versioned

## Technical Requirements

### Backend
- **TR-1.1**: Python 3.8+ with FastAPI framework
- **TR-1.2**: Google Gemini AI API integration
- **TR-1.3**: RESTful API architecture
- **TR-1.4**: Environment-based configuration management

### Frontend
- **TR-2.1**: React 19+ with modern hooks
- **TR-2.2**: Vite for build tooling and development
- **TR-2.3**: TailwindCSS for styling
- **TR-2.4**: React Router for navigation
- **TR-2.5**: Axios for HTTP requests
- **TR-2.6**: Mermaid for diagram rendering

### Infrastructure
- **TR-3.1**: CORS middleware for cross-origin requests
- **TR-3.2**: Environment variable management with dotenv
- **TR-3.3**: Development server on localhost:5173 (frontend) and localhost:8000 (backend)

## API Endpoints

### Core Endpoints
1. `GET /` - Welcome message
2. `GET /health` - Health check
3. `POST /api/chat` - Chat conversation
4. `POST /api/summarize` - Text summarization
5. `POST /api/explain_code` - Code explanation
6. `POST /api/workflow` - Workflow generation
7. `POST /api/flowchart` - Flowchart generation
8. `POST /api/repo` - Repository analysis

## User Stories

### US-1: As a developer, I want to ask coding questions so that I can solve problems quickly
**Acceptance Criteria:**
- Can type questions in chat interface
- Receive relevant, accurate answers
- Conversation history is maintained

### US-2: As a student, I want to understand complex code so that I can learn programming concepts
**Acceptance Criteria:**
- Can paste code snippets
- Receive clear explanations
- Understand purpose and logic

### US-3: As a learner, I want structured learning paths so that I can master new topics systematically
**Acceptance Criteria:**
- Can specify topic and complexity level
- Receive step-by-step workflow
- Workflow is actionable and comprehensive

### US-4: As a developer, I want to visualize code logic so that I can understand control flow better
**Acceptance Criteria:**
- Can input code for flowchart generation
- Receive visual diagram
- Diagram accurately represents logic

### US-5: As a developer, I want to understand GitHub repositories so that I can contribute or learn from them
**Acceptance Criteria:**
- Can provide repository URL
- Receive comprehensive analysis
- Understand architecture and components

## Constraints
- Requires active Google Gemini API key
- Internet connection required for AI processing
- Limited by Gemini API rate limits and quotas
- Browser must support modern JavaScript features

## Future Enhancements
- User authentication and personalized history
- Code snippet saving and organization
- Multi-language support
- Collaborative learning features
- Integration with IDEs and code editors
- Offline mode with cached responses
- Custom AI model fine-tuning
