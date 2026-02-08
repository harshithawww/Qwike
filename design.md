# Qwike - Design Document

## System Architecture

### High-Level Architecture
```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│                 │         │                 │         │                 │
│  React Frontend │◄───────►│  FastAPI Backend│◄───────►│  Gemini AI API  │
│  (Port 5173)    │  HTTP   │  (Port 8000)    │  HTTPS  │                 │
│                 │         │                 │         │                 │
└─────────────────┘         └─────────────────┘         └─────────────────┘
```

### Architecture Pattern
- **Frontend**: Single Page Application (SPA) with component-based architecture
- **Backend**: RESTful API with service layer pattern
- **Communication**: JSON over HTTP/HTTPS
- **State Management**: React hooks for local state

## Component Design

### Frontend Components

#### 1. Layout Component
**Purpose**: Provides consistent navigation and page structure
**Responsibilities**:
- Render navigation bar with links to all features
- Provide outlet for nested routes
- Maintain consistent styling across pages

#### 2. HomePage Component
**Purpose**: Landing page with feature overview
**Responsibilities**:
- Display server health status
- Show feature cards for all capabilities
- Provide navigation to specific features
- Animate entrance for better UX

#### 3. ChatPage Component
**Purpose**: Interactive chat interface for Q&A
**Responsibilities**:
- Render message history
- Handle user input
- Send messages to backend
- Display AI responses with formatting
- Maintain conversation context

#### 4. ExplainPage Component
**Purpose**: Code explanation interface
**Responsibilities**:
- Provide textarea for code input
- Submit code to backend for analysis
- Display formatted explanations
- Support syntax highlighting

#### 5. WorkflowPage Component
**Purpose**: Learning workflow generation
**Responsibilities**:
- Accept topic and complexity level inputs
- Generate structured learning paths
- Display step-by-step workflows
- Format output for readability

#### 6. FlowchartPage Component
**Purpose**: Code-to-flowchart visualization
**Responsibilities**:
- Accept code input
- Generate Mermaid flowchart syntax
- Render visual diagrams
- Handle diagram rendering errors

#### 7. RepoPage Component
**Purpose**: GitHub repository analysis
**Responsibilities**:
- Accept repository URL input
- Fetch and display repository analysis
- Show tech stack and architecture
- Format comprehensive explanations

### Backend Components

#### 1. Main Application (main.py)
**Purpose**: FastAPI application entry point
**Responsibilities**:
- Initialize FastAPI app
- Configure CORS middleware
- Define API routes
- Handle request routing
- Manage error responses

#### 2. GeminiService (gemini_service.py)
**Purpose**: Abstraction layer for Gemini AI interactions
**Responsibilities**:
- Initialize Gemini client
- Manage API authentication
- Implement chat functionality
- Provide specialized methods (summarize, explain_code, etc.)
- Handle API errors and retries

#### 3. Models (models.py)
**Purpose**: Pydantic data models for request/response validation
**Responsibilities**:
- Define request schemas
- Define response schemas
- Validate input data
- Ensure type safety

## Data Flow

### Chat Flow
```
User Input → ChatPage → API Request → Backend Endpoint → GeminiService
                                                              ↓
User Display ← ChatPage ← API Response ← Backend Response ← Gemini API
```

### Code Explanation Flow
```
Code Input → ExplainPage → /api/explain_code → GeminiService.explain_code()
                                                        ↓
Formatted Display ← ExplainPage ← JSON Response ← Gemini Processing
```

## API Design

### Request/Response Models

#### ChatRequest
```json
{
  "message": "string",
  "history": [
    {"role": "user", "content": "string"},
    {"role": "assistant", "content": "string"}
  ]
}
```

#### ChatResponse
```json
{
  "response": "string"
}
```

#### SummaryRequest
```json
{
  "text": "string"
}
```

#### WorkflowRequest
```json
{
  "topic": "string",
  "complexity": "beginner|intermediate|advanced"
}
```

#### FlowchartRequest
```json
{
  "code": "string"
}
```

#### RepoRequest
```json
{
  "url": "string"
}
```

## UI/UX Design

### Design System

#### Color Palette
- **Primary**: Indigo (400-600) - Main actions and highlights
- **Secondary**: Purple/Pink gradient - Branding and headers
- **Success**: Green (400-500) - Positive states
- **Background**: Slate (900-950) - Dark theme base
- **Surface**: White/10 with backdrop blur - Cards and containers
- **Text**: White/Slate-300 - Primary and secondary text

#### Typography
- **Headings**: Bold, tracking-tight, gradient text
- **Body**: Slate-300, leading-relaxed
- **Code**: Monospace with syntax highlighting

#### Spacing
- Consistent padding: 4, 6, 8, 12, 16, 20 units
- Card spacing: 6-8 units gap
- Section spacing: 12-20 units

### Interaction Patterns

#### Buttons
- Hover: Scale up (105%), brightness increase
- Active: Scale down (95%)
- Disabled: Reduced opacity, no interaction

#### Cards
- Hover: Background lightens, border color changes
- Transition: 300ms duration for smooth animations
- Group effects: Icon scales on card hover

#### Forms
- Focus: Border color change, ring effect
- Validation: Real-time feedback
- Submit: Loading state with spinner

### Responsive Design
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px)
- Grid adapts: 1 column → 2 columns → 3 columns
- Touch-friendly targets (minimum 44px)

## Security Design

### API Security
- **CORS**: Configured origins list, credentials support
- **Input Validation**: Pydantic models enforce schemas
- **Environment Variables**: Sensitive data isolated
- **Error Handling**: No sensitive data in error messages

### Frontend Security
- **XSS Prevention**: React's built-in escaping
- **HTTPS**: Required for production
- **API Key Protection**: Never exposed to client
- **Content Security Policy**: Restrict resource loading

## Performance Optimization

### Frontend
- **Code Splitting**: Route-based lazy loading
- **Asset Optimization**: Vite's built-in optimization
- **Caching**: Browser caching for static assets
- **Debouncing**: Input debouncing for API calls

### Backend
- **Async Operations**: FastAPI async endpoints
- **Connection Pooling**: Reuse HTTP connections
- **Response Compression**: Gzip compression
- **Caching**: Consider Redis for frequent queries

## Error Handling

### Frontend Error Handling
- Network errors: Display user-friendly messages
- API errors: Show specific error details
- Validation errors: Inline form feedback
- Fallback UI: Graceful degradation

### Backend Error Handling
- HTTP exceptions: Proper status codes
- Validation errors: 422 with details
- Server errors: 500 with generic message
- Logging: Detailed logs for debugging

## Deployment Architecture

### Development Environment
```
Frontend: npm run dev (Vite dev server)
Backend: uvicorn main:app --reload
Environment: .env file with API keys
```

### Production Considerations
- **Frontend**: Build with `npm run build`, serve static files
- **Backend**: Gunicorn/Uvicorn with multiple workers
- **Environment**: Secure environment variable management
- **Monitoring**: Health checks, logging, metrics
- **Scaling**: Horizontal scaling with load balancer

## Technology Stack Rationale

### Frontend: React + Vite
- **React**: Component reusability, large ecosystem, modern hooks
- **Vite**: Fast HMR, optimized builds, modern tooling
- **TailwindCSS**: Rapid styling, consistent design, small bundle
- **React Router**: Declarative routing, nested routes

### Backend: FastAPI
- **Performance**: Async support, fast execution
- **Developer Experience**: Auto-generated docs, type hints
- **Validation**: Built-in Pydantic validation
- **Modern**: Python 3.8+ features, async/await

### AI: Google Gemini
- **Capabilities**: Advanced language understanding
- **Multimodal**: Text, code, and future image support
- **Performance**: Fast response times
- **Cost**: Competitive pricing

## Database Design (Future)
Currently stateless, but future database schema:

### Users Table
- id, email, password_hash, created_at

### Conversations Table
- id, user_id, title, created_at

### Messages Table
- id, conversation_id, role, content, timestamp

### Workflows Table
- id, user_id, topic, complexity, content, created_at

## Testing Strategy

### Frontend Testing
- Unit tests: Component logic
- Integration tests: API interactions
- E2E tests: User workflows
- Visual regression: UI consistency

### Backend Testing
- Unit tests: Service methods
- Integration tests: API endpoints
- Load tests: Performance under stress
- Security tests: Vulnerability scanning

## Monitoring and Logging

### Metrics to Track
- API response times
- Error rates by endpoint
- User engagement by feature
- Gemini API usage and costs

### Logging Strategy
- Request/response logging
- Error logging with stack traces
- Performance metrics
- User action tracking (privacy-compliant)

## Accessibility

### WCAG 2.1 Compliance
- Keyboard navigation support
- Screen reader compatibility
- Color contrast ratios (4.5:1 minimum)
- Focus indicators
- ARIA labels where needed

## Internationalization (Future)
- i18n library integration
- Language detection
- RTL support
- Locale-specific formatting
