# Sora2 App Prototype - Design Document

## Project Overview

A web-based application that provides an intuitive interface for generating videos using the Sora2 API. The application guides users through a step-by-step process to create detailed video generation prompts with storyboard capabilities, while transforming user-friendly inputs into precise JSON commands for the Sora2 models.

## Core Objectives

- Simplify video generation workflow through guided multi-step prompt creation
- Abstract technical API complexity behind an intuitive UX
- Enable iterative refinement of generated videos
- Support asynchronous video generation with multiple concurrent requests
- Provide foundation for future monetization and subscription features

## Target Users

- Content creators seeking AI-generated video content
- Marketing professionals needing quick video prototypes
- Creative professionals exploring AI video generation
- Users without technical API knowledge

## Model Selection

The application supports two Sora2 model variants:

| Model | Description | Use Case |
|-------|-------------|----------|
| sora2 | Standard model | General video generation with balanced quality and speed |
| sora2-pro | Professional model | Higher quality output, potentially longer processing time |

Users select the model at the beginning of the workflow, which determines the capabilities and processing characteristics for the session.

## Workflow Architecture

### Step-by-Step Prompt Building Process

The application guides users through a structured workflow to construct comprehensive video generation requests:

#### Step 1: Scene Description
- User provides free-form text description of the desired scenario
- Natural language input without technical constraints
- Supports creative expression and conceptual ideas
- Text editor interface with character count guidance

#### Step 2: Reference Upload
- User uploads reference image to guide visual style
- Accepted formats: JPG, PNG
- Image preview with upload validation
- Optional step that enhances generation accuracy

#### Step 3: Visual Parameters Selection

Users configure technical parameters through dropdown menus with visual preview:

**Camera Settings:**
- Camera angles dropdown (options: close-up, wide shot, aerial view, tracking shot, POV, over-the-shoulder)
- Camera movements dropdown (options: static, pan, tilt, dolly, zoom, tracking, crane)
- Lens types dropdown (options: wide-angle, telephoto, macro, fisheye, standard)
- Visual preview appears next to selected option showing representative example

**Lighting Configuration:**
- Lighting types dropdown (options: natural, studio, dramatic, soft, hard, backlighting, rim lighting)
- Time of day dropdown (options: golden hour, midday, twilight, night, dawn, overcast)
- Mood lighting dropdown (options: warm, cool, neutral, high contrast, low-key, high-key)
- Visual preview appears next to selected option showing lighting example

**Video Style:**
- Artistic styles dropdown (options: cinematic, documentary, animation, vintage, noir, surreal)
- Color grading dropdown (options: vibrant, muted, black and white, sepia, desaturated, neon)
- Overall aesthetic dropdown (options: realistic, stylized, abstract, hyperrealistic, minimalist)
- Visual preview appears next to selected option showing style example

**Visual Preview System:**
- Each dropdown selection triggers display of corresponding preview image
- Preview appears immediately adjacent to dropdown control
- Preview images are representative examples of the selected parameter
- Previews update instantly upon selection change
- Multiple previews visible simultaneously for different parameter categories

#### Step 4: Character Dialogue
- Input field for text that characters should speak
- Support for multiple dialogue entries
- Optional step for videos without spoken content

#### Step 5: Video Length and Scene Breakdown
- User selects total video duration
- Duration options presented in predefined ranges (e.g., 5s, 10s, 15s, 30s, 60s)
- User divides total duration into multiple scenes
- Each scene represents a segment of the storyboard
- Scene-level timing and sequencing control

### Storyboard Composition

The application assembles all user inputs into a structured storyboard:

- Visual representation of scene sequence
- Timeline showing scene duration distribution
- Summary of parameters for each scene
- Preview of complete generation request before submission

### API Request Transformation

The application translates user-friendly inputs into structured JSON commands:

- Maps UI selections to API-compatible parameter format
- Combines free-form descriptions with technical parameters
- Structures scene breakdown into API-compliant format
- Includes model selection and configuration
- Validates completeness before transmission

The JSON payload contains:
- Model identifier (sora2 or sora2-pro)
- Scene descriptions with timing
- Visual parameters (camera, lighting, style)
- Reference image data
- Character dialogue instructions
- Technical generation settings

## Asynchronous Processing Model

### Request Submission
- Users can submit multiple video generation requests simultaneously
- Each request receives a unique identifier
- Requests enter processing queue immediately
- User interface remains responsive during processing

### Status Tracking
- Real-time status updates for each submitted request
- Status states: Queued, Processing, Completed, Failed
- Progress indicators where available from API
- Notification system for status changes

### Notification System
- In-app notifications when request status changes
- Visual indicators for completed requests
- Error notifications with actionable information
- Optional: Browser notifications for background processing

### Result Retrieval
- Completed videos accessible through project history
- Video preview within application
- Download capability for generated content
- Metadata display (generation parameters, timestamp, model used)

## Project Management

### Project History
- Persistent storage of all submitted requests
- List view of user's projects with key metadata
- Filtering and sorting capabilities (by date, status, model)
- Search functionality for finding specific projects

### Project Editing Capability
- Users can open previously generated videos
- View original generation parameters
- Create new requests based on existing project
- Modify parameters and resubmit
- Iterative refinement workflow

**Editing Workflow:**
1. User selects completed project from history
2. Application loads original parameters into form
3. User modifies desired parameters
4. User submits as new generation request
5. Both original and new version retained in history

## User Authentication

### Authentication Requirements
- User registration and login required to access application
- Session management for continuous user experience
- Secure credential storage and transmission

### User Profile
- Basic user information storage
- Association of projects with user accounts
- Future support for balance and subscription data

### Authentication Flow
- Registration: Email and password with validation
- Login: Credential verification with session creation
- Password recovery mechanism
- Session persistence across browser sessions
- Logout functionality

## Data Model

### User Entity
- Unique user identifier
- Email address (unique, required)
- Password (hashed, required)
- Registration timestamp
- Last login timestamp
- Account status (active, suspended)
- Future: Balance field for monetization
- Future: Subscription tier information

### Project Entity
- Unique project identifier
- User identifier (foreign key)
- Project name (auto-generated or user-defined)
- Model selection (sora2 or sora2-pro)
- Creation timestamp
- Last modified timestamp
- Project status (draft, submitted, processing, completed, failed)

### Generation Request Entity
- Unique request identifier
- Project identifier (foreign key)
- Request timestamp
- Scene description (free-form text)
- Reference image URL or storage path
- Camera parameters (JSON structure)
- Lighting parameters (JSON structure)
- Style parameters (JSON structure)
- Character dialogue data
- Video duration and scene breakdown
- API request payload (stored JSON)
- API response data (stored JSON)
- Processing status
- Result URL (video location)
- Error messages (if failed)

### Relationships
- One User has many Projects
- One Project has many Generation Requests (original + edits)
- Generation Requests link to parent request for edit tracking

## Technology Stack

### Recommended Technology Stack for MVP

**Architecture Pattern:**
- Monorepo structure with frontend and backend in single repository
- Clear separation of concerns between client and server
- Shared TypeScript types between frontend and backend

**Frontend Stack:**
- **Framework:** Next.js 14+ (React-based with App Router)
  - Built-in routing and API routes
  - Server-side rendering capabilities
  - Image optimization
  - TypeScript support out of the box
- **Language:** TypeScript
- **UI Library:** React 18+
- **Styling:** Tailwind CSS for rapid UI development
- **State Management:** React Context API + React Query for server state
- **Form Handling:** React Hook Form with Zod validation
- **HTTP Client:** Axios or native fetch with React Query
- **File Upload:** React Dropzone
- **Video Player:** Video.js or React Player

**Backend Stack:**
- **Runtime:** Node.js 20+ LTS
- **Framework:** Express.js with TypeScript
- **Language:** TypeScript
- **API Style:** RESTful API
- **Authentication:** JWT (jsonwebtoken) + bcrypt for password hashing
- **Session Management:** express-session with connect-pg-simple
- **Job Queue:** Bull (Redis-based) for asynchronous video processing
- **File Upload:** Multer for handling multipart/form-data
- **Validation:** Zod for request validation
- **ORM:** Prisma for database access

**Database:**
- **Primary Database:** PostgreSQL 15+
  - Relational structure for users, projects, requests
  - JSONB support for flexible parameter storage
  - Strong consistency guarantees
- **Cache/Queue:** Redis 7+
  - Session storage
  - Job queue for Bull
  - Caching layer for frequently accessed data

**File Storage:**
- **Development:** Local file system
- **Production:** AWS S3 or compatible object storage
  - Reference image storage
  - Generated video storage
  - Signed URLs for secure access

**Development Tools:**
- **Package Manager:** pnpm (fast, efficient disk space usage)
- **Code Quality:** ESLint + Prettier
- **Git Hooks:** Husky + lint-staged
- **API Testing:** Jest + Supertest
- **E2E Testing:** Playwright (future)

**DevOps & Deployment:**
- **Containerization:** Docker + Docker Compose
- **Environment Management:** dotenv
- **Process Management:** PM2 (production)
- **Logging:** Winston or Pino
- **Monitoring:** Future consideration

### Technology Considerations

### Frontend Requirements
- Responsive web interface
- Multi-step form wizard component
- Image upload with preview
- Dropdown controls with visual preview integration for parameters
- Preview image display system synchronized with dropdown selections
- Real-time status updates (polling or websocket)
- Video player for result preview
- Project list with filtering
- Image asset library for parameter previews

### Backend Requirements
- RESTful API or GraphQL for frontend communication
- Authentication service with session management
- Integration with Sora2 API
- Asynchronous job queue management
- File storage for reference images and generated videos
- Database for user and project persistence
- Notification service

### External Integration
- Sora2 API endpoints
- Image storage service
- Video storage and delivery
- Future: Payment gateway for monetization
- Future: Email service for notifications

## Security Considerations

- HTTPS encryption for all communications
- Password hashing with industry-standard algorithms
- Input validation and sanitization
- File upload restrictions and validation
- Rate limiting on API requests
- User data isolation and access control
- Secure storage of API credentials
- Protection against common web vulnerabilities (XSS, CSRF, injection attacks)

## Future Monetization Framework

The MVP design accommodates future monetization features:

### User Balance System
- Balance field in user profile
- Transaction history tracking
- Balance deduction per operation
- Top-up mechanism integration

### Cost Structure
- Different costs for sora2 vs sora2-pro models
- Variable pricing based on video duration
- Additional costs for premium features

### Subscription Model
- Tier-based access (free, basic, premium, enterprise)
- Monthly credit allocation per tier
- Subscription management interface
- Payment processing integration

### Implementation Approach
- Database schema includes balance and subscription fields
- API endpoints designed with cost calculation hooks
- UI includes balance display placeholder
- Backend logic structured for future payment integration

## MVP Scope Boundaries

### Included in MVP
- User registration and authentication
- Model selection (sora2, sora2-pro)
- Five-step prompt building workflow
- Reference image upload
- Camera, lighting, style parameter selection
- Character dialogue input
- Video duration and scene breakdown
- Storyboard preview
- API request submission
- Asynchronous processing with status tracking
- Project history with editing capability
- Basic notification system
- Video preview and download

### Excluded from MVP (Future Versions)
- Actual payment processing
- Balance deduction mechanism
- Subscription tier enforcement
- Advanced video editing tools
- Collaboration features
- Social sharing capabilities
- Advanced analytics
- Mobile applications
- Third-party integrations beyond Sora2 API

## User Journey

### First-Time User Flow
1. User arrives at landing page
2. User registers account
3. User logs in
4. User views empty project dashboard
5. User clicks "Create New Project"
6. User selects model (sora2 or sora2-pro)
7. User proceeds through five-step workflow
8. User reviews storyboard preview
9. User submits request
10. User receives confirmation and request ID
11. User views request in project list with "Processing" status
12. User receives notification when processing completes
13. User opens completed project to view video
14. User downloads or edits video

### Returning User Flow
1. User logs in
2. User views project dashboard with existing projects
3. User can either:
   - Create new project (follows creation flow)
   - View completed project
   - Edit existing project (loads parameters, modifies, resubmits)
   - Check status of processing requests

### Editing Flow
1. User selects completed project from history
2. Application displays project details and video preview
3. User clicks "Edit and Regenerate"
4. Application loads original parameters into workflow form
5. User navigates through steps, modifying desired parameters
6. User submits modified request
7. New request created and linked to original
8. Both versions visible in project history

## API Integration Strategy

### Sora2 API Assumptions
- RESTful or similar HTTP-based API
- Authentication via API key or token
- Endpoint for video generation submission
- Support for JSON payload with generation parameters
- Asynchronous response model with job ID
- Status check endpoint for polling
- Result retrieval endpoint
- Support for image upload or URL reference

### Application API Wrapper
- Backend service abstracts Sora2 API complexity
- Handles authentication with Sora2 service
- Transforms application data model to Sora2 format
- Manages polling or webhook for status updates
- Stores results and links to projects
- Implements retry logic and error handling
- Monitors API usage and quotas

## Error Handling

### User Input Validation
- Required field enforcement
- Image format and size validation
- Character limits on text inputs
- Duration constraints based on model capabilities

### API Error Scenarios
- Authentication failures
- Insufficient quota or rate limiting
- Invalid parameter combinations
- Processing failures
- Timeout handling
- Network connectivity issues

### User Communication
- Clear error messages in user-friendly language
- Actionable guidance for resolution
- Support contact information for unresolvable issues
- Error logging for debugging and support

## Performance Considerations

### Response Time Targets
- Page load: Under 2 seconds
- Form interactions: Immediate feedback
- Image upload: Progress indicator for files over 1MB
- API submission: Confirmation within 3 seconds
- Status polling: Updates every 10-30 seconds

### Scalability Approach
- Stateless backend architecture for horizontal scaling
- Asynchronous job processing to handle load
- CDN for static assets
- Database indexing on frequently queried fields
- Caching strategy for user sessions and project lists

## Success Metrics

### User Engagement
- User registration rate
- Project creation rate
- Request submission rate
- Project editing/iteration rate
- User retention (return visits)

### Technical Performance
- API request success rate
- Average processing time
- Error rate and types
- System uptime
- Concurrent user capacity

### Business Readiness
- MVP feature completion
- User feedback collection
- Monetization infrastructure readiness
- Scalability validation

## Implementation Roadmap

### Phase 1: Project Setup and Foundation (Week 1)

**Goal:** Establish development environment and basic project structure

**Tasks:**
- Initialize monorepo structure with pnpm workspaces
- Set up Next.js frontend application
- Set up Express backend application
- Configure TypeScript for both frontend and backend
- Set up PostgreSQL database with Docker
- Set up Redis for session and queue management
- Configure Prisma ORM with initial schema
- Set up ESLint, Prettier, and Husky
- Create Docker Compose for local development
- Initialize Git repository with proper .gitignore

**Deliverables:**
- Running development environment
- Database connection established
- Basic health check endpoints
- Development documentation (README)

### Phase 2: Authentication System (Week 1-2)

**Goal:** Implement user registration and login functionality

**Tasks:**
- Design and implement User database schema
- Create registration API endpoint with validation
- Create login API endpoint with JWT generation
- Implement password hashing with bcrypt
- Create session management with Redis
- Build registration page UI
- Build login page UI
- Implement protected route middleware
- Create authentication context in frontend
- Add logout functionality

**Deliverables:**
- Working registration and login flow
- Protected API routes
- User session persistence
- Authentication UI pages

### Phase 3: Project Management Core (Week 2-3)

**Goal:** Implement project creation and listing functionality

**Tasks:**
- Design Project and GenerationRequest database schemas
- Implement project creation API
- Implement project listing API with pagination
- Implement project detail API
- Build project dashboard UI
- Create project list component with filtering
- Implement project detail view
- Add project status tracking

**Deliverables:**
- Project CRUD operations
- Project dashboard interface
- Project list with filtering

### Phase 4: Multi-Step Prompt Builder (Week 3-5)

**Goal:** Create the five-step video generation workflow

**Tasks:**

**Step 1 - Scene Description:**
- Build text editor component with character count
- Implement form state management
- Add validation for description input

**Step 2 - Reference Upload:**
- Implement image upload API endpoint
- Set up file storage (local or S3)
- Build image upload UI with drag-and-drop
- Add image preview functionality
- Implement file size and format validation

**Step 3 - Visual Parameters:**
- Create dropdown components for camera, lighting, style
- Build visual preview system
- Prepare or source preview images for each parameter option
- Implement preview image display logic
- Create responsive layout for parameters and previews

**Step 4 - Character Dialogue:**
- Build dialogue input component
- Support multiple dialogue entries
- Implement add/remove dialogue functionality

**Step 5 - Duration and Scenes:**
- Create duration selection UI
- Build scene breakdown interface
- Implement scene timing controls
- Add scene validation logic

**Integration:**
- Create multi-step wizard navigation
- Implement progress indicator
- Add step validation
- Build storyboard preview component
- Implement form data persistence across steps

**Deliverables:**
- Complete five-step workflow UI
- Form validation at each step
- Storyboard preview functionality
- Draft project saving

### Phase 5: Sora2 API Integration (Week 5-6)

**Goal:** Connect to Sora2 API and implement video generation submission

**Tasks:**
- Research and document Sora2 API specifications
- Create Sora2 API client service
- Implement API authentication handling
- Build JSON payload transformation logic
- Create video generation submission endpoint
- Implement API request storage in database
- Set up error handling for API failures
- Add API rate limiting and quota tracking
- Create job queue with Bull for request processing
- Implement retry logic for failed requests

**Deliverables:**
- Working Sora2 API integration
- Request submission functionality
- Job queue system
- Error handling and logging

### Phase 6: Asynchronous Processing and Notifications (Week 6-7)

**Goal:** Implement status tracking and notification system

**Tasks:**
- Create job worker for processing video requests
- Implement status polling mechanism for Sora2 API
- Build status update API endpoints
- Create notification service
- Implement in-app notification UI
- Add real-time status updates (polling or websocket)
- Build notification center component
- Implement video result retrieval and storage
- Add video download functionality

**Deliverables:**
- Asynchronous video processing
- Real-time status updates
- Notification system
- Video preview and download

### Phase 7: Project History and Editing (Week 7-8)

**Goal:** Enable users to view history and edit previous projects

**Tasks:**
- Implement project history API with filtering and sorting
- Build project history UI with search functionality
- Create project detail view with all parameters
- Implement "Edit and Regenerate" functionality
- Add version tracking for edited projects
- Create comparison view for original and edited versions
- Implement project deletion (soft delete)

**Deliverables:**
- Complete project history interface
- Edit and regenerate workflow
- Version tracking system

### Phase 8: Polish and Testing (Week 8-9)

**Goal:** Refine user experience and ensure stability

**Tasks:**
- Conduct user experience testing
- Fix bugs and usability issues
- Optimize performance (database queries, image loading)
- Implement loading states and error messages
- Add input validation improvements
- Create user documentation or help tooltips
- Write unit tests for critical backend logic
- Write integration tests for API endpoints
- Conduct security audit
- Optimize Docker images for production

**Deliverables:**
- Stable, tested application
- Improved user experience
- Test coverage for critical paths
- Production-ready deployment

### Phase 9: MVP Deployment (Week 9-10)

**Goal:** Deploy MVP to production environment

**Tasks:**
- Set up production hosting environment
- Configure production database
- Set up production file storage (S3 or equivalent)
- Configure environment variables for production
- Set up SSL certificates
- Configure domain and DNS
- Deploy application
- Set up monitoring and logging
- Create backup strategy
- Document deployment process

**Deliverables:**
- Live production application
- Monitoring and alerting system
- Backup and recovery procedures
- Deployment documentation

### Post-MVP: Iteration and Enhancement

**Based on user feedback:**
- Collect usage analytics
- Gather user feedback
- Identify pain points and improvement opportunities
- Prioritize feature enhancements
- Begin monetization implementation

## Development Guidelines

### Code Organization

**Monorepo Structure:**
```
project-root/
├── apps/
│   ├── frontend/          (Next.js application)
│   └── backend/           (Express API)
├── packages/
│   ├── shared-types/      (Shared TypeScript types)
│   └── shared-utils/      (Shared utilities)
├── docker/
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   └── docker-compose.yml
├── docs/
│   └── api-documentation.md
├── .env.example
├── .gitignore
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

**Frontend Structure:**
```
apps/frontend/
├── src/
│   ├── app/               (Next.js App Router pages)
│   ├── components/        (React components)
│   │   ├── auth/
│   │   ├── projects/
│   │   ├── wizard/
│   │   └── common/
│   ├── lib/               (Utilities and helpers)
│   ├── hooks/             (Custom React hooks)
│   ├── contexts/          (React contexts)
│   ├── services/          (API client services)
│   ├── types/             (TypeScript types)
│   └── styles/            (Global styles)
├── public/                (Static assets, preview images)
├── next.config.js
├── tailwind.config.js
└── tsconfig.json
```

**Backend Structure:**
```
apps/backend/
├── src/
│   ├── routes/            (API route handlers)
│   │   ├── auth.routes.ts
│   │   ├── projects.routes.ts
│   │   └── generation.routes.ts
│   ├── controllers/       (Business logic)
│   ├── services/          (External service integrations)
│   │   ├── sora2.service.ts
│   │   ├── storage.service.ts
│   │   └── queue.service.ts
│   ├── middleware/        (Express middleware)
│   │   ├── auth.middleware.ts
│   │   └── validation.middleware.ts
│   ├── models/            (Prisma client and types)
│   ├── workers/           (Bull queue workers)
│   ├── utils/             (Helper functions)
│   └── config/            (Configuration files)
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── tests/
└── tsconfig.json
```

### Coding Standards

**TypeScript Usage:**
- Strict mode enabled
- Explicit return types for functions
- Avoid `any` type, use `unknown` if necessary
- Use interfaces for object shapes
- Use type aliases for unions and complex types

**Naming Conventions:**
- PascalCase for components and classes
- camelCase for functions, variables, and methods
- UPPER_SNAKE_CASE for constants and environment variables
- kebab-case for file names

**Component Guidelines:**
- Functional components with TypeScript
- Props interfaces defined for all components
- Extract reusable logic into custom hooks
- Keep components focused and single-responsibility

**API Design:**
- RESTful conventions
- Consistent response format (success/error structure)
- Proper HTTP status codes
- Request validation with Zod schemas
- Error handling middleware

**Database Guidelines:**
- Use Prisma migrations for schema changes
- Index frequently queried fields
- Use transactions for multi-step operations
- Implement soft deletes for user data

**Security Best Practices:**
- Never commit secrets or API keys
- Use environment variables for configuration
- Validate and sanitize all user inputs
- Implement rate limiting on public endpoints
- Use parameterized queries (Prisma handles this)
- Hash passwords with bcrypt (min 10 rounds)
- Use HTTPS in production
- Implement CORS properly

### Testing Strategy

**Unit Tests:**
- Test utility functions and helpers
- Test service layer business logic
- Test data transformation functions

**Integration Tests:**
- Test API endpoints with real database (test DB)
- Test authentication flows
- Test file upload functionality

**E2E Tests (Future):**
- Test complete user workflows
- Test multi-step form submission
- Test project editing flow

### Environment Configuration

**Required Environment Variables:**

**Backend:**
- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection string
- `JWT_SECRET` - Secret key for JWT signing
- `SESSION_SECRET` - Secret key for session signing
- `SORA2_API_KEY` - Sora2 API authentication key
- `SORA2_API_URL` - Sora2 API base URL
- `FILE_STORAGE_TYPE` - local or s3
- `AWS_S3_BUCKET` - S3 bucket name (if using S3)
- `AWS_ACCESS_KEY_ID` - AWS credentials (if using S3)
- `AWS_SECRET_ACCESS_KEY` - AWS credentials (if using S3)
- `PORT` - Server port (default 3001)

**Frontend:**
- `NEXT_PUBLIC_API_URL` - Backend API URL
- `NEXT_PUBLIC_APP_URL` - Frontend app URL

## Next Steps After MVP

1. **User Testing and Feedback**
   - Collect user experience feedback
   - Identify usability issues
   - Validate workflow effectiveness

2. **Monetization Implementation**
   - Integrate payment gateway
   - Implement balance system
   - Deploy subscription tiers
   - Configure pricing structure

3. **Feature Enhancement**
   - Advanced editing tools
   - Batch processing
   - Template library
   - Collaboration features

4. **Platform Expansion**
   - Mobile applications
   - Desktop applications
   - API for third-party integration

5. **Optimization**
   - Performance tuning
   - Cost optimization
   - Enhanced caching
   - Advanced analytics
