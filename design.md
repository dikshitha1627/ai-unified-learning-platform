# Design Document: AI-Powered Unified Learning Platform

## Overview

The AI-powered unified learning platform is a cloud-native, microservices-based system that consolidates learning content delivery, coding practice, assessments, progress tracking, and credential management into a single intelligent platform. The system leverages AI/ML capabilities to provide personalized learning paths, intelligent mentorship, automated skill validation, and adaptive content recommendations.

The platform targets students and developers in India, particularly those from tier-2 and tier-3 institutions, early-career developers, and self-learners. It addresses the critical problem of fragmented learning experiences by unifying multiple learning activities while providing AI-driven personalization and guidance.

### Key Design Principles

1. **Modularity**: Microservices architecture enabling independent development, deployment, and scaling
2. **AI-First**: Machine learning models integrated throughout for personalization, assessment, and validation
3. **Scalability**: Cloud-native design supporting 100,000+ concurrent users
4. **Security**: End-to-end encryption, secure credential storage, and compliance with data protection regulations
5. **User-Centric**: Intuitive interfaces optimized for the target user base in India

## Architecture

### High-Level Architecture

The platform follows a microservices architecture deployed on cloud infrastructure (AWS/GCP/Azure). The system is organized into the following layers:

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  (Web App, Mobile App - React/React Native)                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   API Gateway Layer                          │
│  (Authentication, Rate Limiting, Routing)                   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  Service Mesh Layer                          │
│  (Service Discovery, Load Balancing, Circuit Breaking)      │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   Core       │   │   AI/ML      │   │  Platform    │
│   Services   │   │   Services   │   │  Services    │
└──────────────┘   └──────────────┘   └──────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    Data Layer                                │
│  (Databases, Cache, Object Storage, Message Queue)          │
└─────────────────────────────────────────────────────────────┘
```

### Service Architecture

The platform consists of the following microservices:

**Core Services:**
- **User Service**: User registration, authentication, profile management
- **Content Service**: Learning content storage, retrieval, and management
- **Assessment Service**: Assessment creation, delivery, and evaluation
- **Progress Service**: Progress tracking, analytics, and reporting
- **Credential Service**: Digital credential generation, storage, and verification

**AI/ML Services:**
- **Learning Path Service**: Personalized learning path generation and adaptation
- **AI Mentor Service**: Intelligent recommendations, guidance, and question answering
- **Skill Validation Service**: AI-based skill assessment and validation
- **Recommendation Service**: Content and resource recommendations

**Platform Services:**
- **Code Execution Service**: Secure sandbox for running user code
- **Search Service**: Full-text search and content discovery
- **Notification Service**: Email, push notifications, and in-app alerts
- **Analytics Service**: Platform-wide analytics and insights

### Technology Stack

**Frontend:**
- Web: React with TypeScript, Redux for state management
- Mobile: React Native for cross-platform mobile apps
- UI Framework: Material-UI or Ant Design

**Backend:**
- API Gateway: Kong or AWS API Gateway
- Services: Node.js (TypeScript) or Python (FastAPI)
- Service Mesh: Istio or Linkerd
- Message Queue: Apache Kafka or AWS SQS
- Cache: Redis

**AI/ML:**
- ML Framework: TensorFlow or PyTorch
- NLP: Hugging Face Transformers
- ML Serving: TensorFlow Serving or TorchServe
- Vector Database: Pinecone or Weaviate (for semantic search)

**Data Storage:**
- Primary Database: PostgreSQL (user data, content metadata)
- Document Store: MongoDB (learning content, assessments)
- Object Storage: AWS S3 or Google Cloud Storage (videos, files)
- Search Engine: Elasticsearch or OpenSearch

**Infrastructure:**
- Container Orchestration: Kubernetes
- CI/CD: GitHub Actions or GitLab CI
- Monitoring: Prometheus, Grafana, ELK Stack
- Cloud Provider: AWS, GCP, or Azure

## Components and Interfaces

### 1. User Service

**Responsibilities:**
- User registration and authentication
- Profile management and updates
- Session management
- Role-based access control

**Key Interfaces:**

```typescript
interface UserService {
  // User registration
  registerUser(userData: UserRegistrationData): Promise<UserProfile>
  
  // Authentication
  authenticateUser(credentials: LoginCredentials): Promise<AuthToken>
  refreshToken(refreshToken: string): Promise<AuthToken>
  
  // Profile management
  getUserProfile(userId: string): Promise<UserProfile>
  updateUserProfile(userId: string, updates: ProfileUpdates): Promise<UserProfile>
  deleteUser(userId: string): Promise<void>
  
  // Access control
  validatePermissions(userId: string, resource: string, action: string): Promise<boolean>
}

interface UserRegistrationData {
  email: string
  password: string
  name: string
  role: 'student' | 'developer' | 'job_seeker'
  institution?: string
  goals?: string[]
}

interface UserProfile {
  userId: string
  email: string
  name: string
  role: string
  institution?: string
  goals: string[]
  skillProfile: SkillProfile
  createdAt: Date
  updatedAt: Date
}

interface SkillProfile {
  skills: Skill[]
  completedContent: string[]
  assessmentScores: AssessmentScore[]
  validatedSkills: ValidatedSkill[]
  proficiencyLevels: Map<string, ProficiencyLevel>
}
```

**Data Storage:**
- PostgreSQL for user accounts and profiles
- Redis for session management and caching

**Security:**
- Password hashing using bcrypt or Argon2
- JWT tokens for authentication
- Refresh token rotation
- Rate limiting on authentication endpoints

### 2. Content Service

**Responsibilities:**
- Store and manage learning content
- Content versioning and updates
- Content metadata and categorization
- Content delivery and streaming

**Key Interfaces:**

```typescript
interface ContentService {
  // Content retrieval
  getContent(contentId: string): Promise<LearningContent>
  getContentByPath(pathId: string): Promise<LearningContent[]>
  searchContent(query: SearchQuery): Promise<SearchResults>
  
  // Content management
  createContent(content: ContentCreationData): Promise<LearningContent>
  updateContent(contentId: string, updates: ContentUpdates): Promise<LearningContent>
  deleteContent(contentId: string): Promise<void>
  
  // Content organization
  getContentCategories(): Promise<Category[]>
  getContentByCategory(categoryId: string): Promise<LearningContent[]>
}

interface LearningContent {
  contentId: string
  title: string
  description: string
  type: 'video' | 'text' | 'interactive' | 'external_link'
  category: string
  difficulty: 'beginner' | 'intermediate' | 'advanced'
  duration: number // in minutes
  prerequisites: string[]
  learningObjectives: string[]
  contentUrl: string
  metadata: ContentMetadata
  createdAt: Date
  updatedAt: Date
}

interface SearchQuery {
  query: string
  filters?: {
    type?: string[]
    category?: string[]
    difficulty?: string[]
  }
  userId?: string // for personalized ranking
  limit?: number
  offset?: number
}
```

**Data Storage:**
- MongoDB for content metadata and structure
- S3/Cloud Storage for video files, documents, and media
- CDN for content delivery across India

### 3. Learning Path Service

**Responsibilities:**
- Generate personalized learning paths using AI
- Adapt paths based on user progress and performance
- Recommend next learning activities
- Optimize learning sequences

**Key Interfaces:**

```typescript
interface LearningPathService {
  // Path generation
  generateLearningPath(userId: string, goals: LearningGoals): Promise<LearningPath>
  
  // Path adaptation
  adaptLearningPath(userId: string, progressData: ProgressData): Promise<LearningPath>
  
  // Path retrieval
  getLearningPath(userId: string): Promise<LearningPath>
  getNextActivity(userId: string): Promise<LearningActivity>
  
  // Path modification
  updateLearningPath(userId: string, modifications: PathModifications): Promise<LearningPath>
}

interface LearningGoals {
  targetSkills: string[]
  timeframe: number // in weeks
  currentSkillLevel: SkillLevel
  learningPreferences: LearningPreferences
}

interface LearningPath {
  pathId: string
  userId: string
  goals: LearningGoals
  activities: LearningActivity[]
  estimatedDuration: number
  progress: number // 0-100
  createdAt: Date
  updatedAt: Date
}

interface LearningActivity {
  activityId: string
  type: 'content' | 'practice' | 'assessment' | 'project'
  contentId: string
  title: string
  description: string
  estimatedTime: number
  prerequisites: string[]
  completed: boolean
  order: number
}
```

**AI/ML Components:**
- **Path Generation Model**: Uses collaborative filtering and content-based filtering to create personalized paths
- **Skill Graph**: Knowledge graph representing skill dependencies and relationships
- **Optimization Algorithm**: Sequences learning activities to maximize learning efficiency
- **Adaptation Engine**: Adjusts paths based on user performance using reinforcement learning

**Data Storage:**
- PostgreSQL for learning path metadata
- Neo4j or similar graph database for skill relationships
- Redis for caching active learning paths

### 4. AI Mentor Service

**Responsibilities:**
- Provide contextual recommendations and guidance
- Answer user questions using NLP
- Detect learning struggles and suggest interventions
- Explain recommendations and reasoning

**Key Interfaces:**

```typescript
interface AIMentorService {
  // Guidance and recommendations
  getRecommendations(userId: string, context: MentorContext): Promise<Recommendation[]>
  
  // Question answering
  answerQuestion(userId: string, question: string): Promise<MentorResponse>
  
  // Proactive interventions
  detectStruggle(userId: string, activityData: ActivityData): Promise<Intervention | null>
  
  // Explanations
  explainRecommendation(recommendationId: string): Promise<Explanation>
}

interface MentorContext {
  currentActivity?: string
  recentProgress: ProgressData
  strugglingAreas?: string[]
  requestType: 'guidance' | 'next_steps' | 'help'
}

interface Recommendation {
  recommendationId: string
  type: 'content' | 'practice' | 'prerequisite' | 'alternative'
  targetId: string
  title: string
  reasoning: string
  expectedBenefit: string
  priority: number
}

interface MentorResponse {
  answer: string
  confidence: number
  relatedContent: string[]
  followUpQuestions: string[]
}

interface Intervention {
  type: 'alternative_resource' | 'prerequisite' | 'break_suggestion' | 'peer_help'
  message: string
  suggestedActions: Action[]
}
```

**AI/ML Components:**
- **Recommendation Engine**: Uses user behavior, progress data, and content similarity
- **Question Answering Model**: Fine-tuned transformer model (BERT/GPT) for educational Q&A
- **Struggle Detection**: Analyzes time spent, attempts, and error patterns
- **Explanation Generator**: Generates natural language explanations for recommendations

**Data Storage:**
- Vector database (Pinecone/Weaviate) for semantic search
- PostgreSQL for recommendation history
- Redis for real-time context caching

### 5. Code Execution Service

**Responsibilities:**
- Execute user code in secure sandboxes
- Support multiple programming languages
- Enforce resource limits and timeouts
- Return execution results and test outcomes

**Key Interfaces:**

```typescript
interface CodeExecutionService {
  // Code execution
  executeCode(request: ExecutionRequest): Promise<ExecutionResult>
  
  // Test evaluation
  runTests(code: string, testCases: TestCase[], language: string): Promise<TestResults>
  
  // Language support
  getSupportedLanguages(): Promise<Language[]>
}

interface ExecutionRequest {
  code: string
  language: 'python' | 'javascript' | 'java' | 'cpp' | 'go'
  input?: string
  timeout: number // in seconds
  memoryLimit: number // in MB
}

interface ExecutionResult {
  success: boolean
  output?: string
  error?: string
  executionTime: number
  memoryUsed: number
  exitCode: number
}

interface TestCase {
  input: string
  expectedOutput: string
  description?: string
}

interface TestResults {
  passed: number
  failed: number
  total: number
  testCases: TestCaseResult[]
  overallSuccess: boolean
}
```

**Implementation:**
- **Sandbox Technology**: Docker containers with resource limits
- **Execution Queue**: Kafka or RabbitMQ for managing execution requests
- **Language Runtimes**: Separate container images for each supported language
- **Security**: Network isolation, filesystem restrictions, CPU/memory limits

**Data Storage:**
- Redis for execution queue
- S3 for storing user code submissions
- PostgreSQL for execution history and statistics

### 6. Assessment Service

**Responsibilities:**
- Create and manage assessments
- Deliver assessments to users
- Evaluate responses automatically
- Provide detailed feedback

**Key Interfaces:**

```typescript
interface AssessmentService {
  // Assessment management
  createAssessment(assessment: AssessmentCreationData): Promise<Assessment>
  getAssessment(assessmentId: string): Promise<Assessment>
  
  // Assessment delivery
  startAssessment(userId: string, assessmentId: string): Promise<AssessmentSession>
  submitResponse(sessionId: string, questionId: string, response: Response): Promise<void>
  completeAssessment(sessionId: string): Promise<AssessmentResult>
  
  // Evaluation
  evaluateAssessment(sessionId: string): Promise<AssessmentResult>
  provideFeedback(sessionId: string): Promise<Feedback>
}

interface Assessment {
  assessmentId: string
  title: string
  description: string
  type: 'quiz' | 'coding' | 'project'
  questions: Question[]
  duration: number // in minutes
  passingScore: number
  difficulty: string
  skillsAssessed: string[]
}

interface Question {
  questionId: string
  type: 'multiple_choice' | 'coding' | 'short_answer'
  text: string
  options?: string[] // for multiple choice
  correctAnswer?: string
  testCases?: TestCase[] // for coding questions
  points: number
}

interface AssessmentResult {
  sessionId: string
  userId: string
  assessmentId: string
  score: number
  maxScore: number
  passed: boolean
  completedAt: Date
  timeSpent: number
  questionResults: QuestionResult[]
}

interface Feedback {
  overallFeedback: string
  strengths: string[]
  areasForImprovement: string[]
  questionFeedback: QuestionFeedback[]
  recommendedContent: string[]
}
```

**Data Storage:**
- MongoDB for assessment definitions and questions
- PostgreSQL for assessment sessions and results
- Redis for active assessment sessions

### 7. Progress Service

**Responsibilities:**
- Track user progress across all activities
- Calculate progress metrics and statistics
- Generate progress reports and visualizations
- Provide real-time progress updates

**Key Interfaces:**

```typescript
interface ProgressService {
  // Progress tracking
  recordActivity(userId: string, activity: ActivityRecord): Promise<void>
  getProgress(userId: string): Promise<ProgressData>
  getProgressBySkill(userId: string, skillId: string): Promise<SkillProgress>
  
  // Analytics
  getProgressAnalytics(userId: string, timeRange: TimeRange): Promise<Analytics>
  getEstimatedCompletion(userId: string, pathId: string): Promise<EstimatedCompletion>
  
  // Reporting
  generateProgressReport(userId: string, options: ReportOptions): Promise<ProgressReport>
}

interface ActivityRecord {
  activityType: 'content_view' | 'practice_complete' | 'assessment_complete'
  activityId: string
  timestamp: Date
  duration: number
  outcome?: 'success' | 'failure' | 'partial'
  score?: number
  metadata?: Record<string, any>
}

interface ProgressData {
  userId: string
  totalActivitiesCompleted: number
  totalTimeSpent: number // in minutes
  currentStreak: number // in days
  skillProgress: Map<string, SkillProgress>
  recentActivities: ActivityRecord[]
  milestones: Milestone[]
}

interface SkillProgress {
  skillId: string
  skillName: string
  proficiencyLevel: 'beginner' | 'intermediate' | 'advanced' | 'expert'
  progressPercentage: number
  activitiesCompleted: number
  lastActivityDate: Date
}

interface Analytics {
  learningTrends: TrendData[]
  timeDistribution: TimeDistribution
  skillGrowth: SkillGrowthData[]
  comparisonToPeers?: PeerComparison
}
```

**Data Storage:**
- PostgreSQL for progress records and metrics
- Time-series database (InfluxDB or TimescaleDB) for analytics
- Redis for real-time progress caching

### 8. Skill Validation Service

**Responsibilities:**
- Analyze user projects and code for skill validation
- Evaluate skills based on multiple data points
- Assign proficiency levels
- Generate skill validation reports

**Key Interfaces:**

```typescript
interface SkillValidationService {
  // Skill validation
  validateSkill(userId: string, skillId: string): Promise<ValidationResult>
  submitProjectForValidation(userId: string, project: ProjectSubmission): Promise<ValidationResult>
  
  // Skill analysis
  analyzeCode(code: string, language: string): Promise<CodeAnalysis>
  evaluateSkillProficiency(userId: string, skillId: string): Promise<ProficiencyLevel>
  
  // Validation reports
  getValidationReport(validationId: string): Promise<ValidationReport>
}

interface ProjectSubmission {
  projectId: string
  title: string
  description: string
  repositoryUrl?: string
  codeFiles: CodeFile[]
  skillsClaimed: string[]
}

interface ValidationResult {
  validationId: string
  userId: string
  skillId: string
  validated: boolean
  proficiencyLevel: ProficiencyLevel
  confidence: number
  evidence: Evidence[]
  generatedAt: Date
}

interface CodeAnalysis {
  codeQuality: number // 0-100
  complexity: number
  bestPractices: BestPracticeCheck[]
  patterns: string[]
  issues: CodeIssue[]
}

interface ValidationReport {
  validationId: string
  summary: string
  assessmentCriteria: Criterion[]
  evidenceUsed: Evidence[]
  proficiencyJustification: string
  recommendations: string[]
}

type ProficiencyLevel = 'beginner' | 'intermediate' | 'advanced' | 'expert'
```

**AI/ML Components:**
- **Code Analysis Model**: Static analysis + ML model for code quality assessment
- **Skill Inference Model**: Combines assessment scores, practice performance, and project analysis
- **Proficiency Classifier**: Multi-class classifier for proficiency level assignment
- **Evidence Aggregator**: Weighs different evidence types for validation

**Data Storage:**
- PostgreSQL for validation results and reports
- S3 for storing project submissions
- MongoDB for code analysis results

### 9. Credential Service

**Responsibilities:**
- Generate digital credentials and certificates
- Store credentials securely
- Provide credential verification
- Enable credential sharing

**Key Interfaces:**

```typescript
interface CredentialService {
  // Credential generation
  generateCredential(userId: string, achievement: Achievement): Promise<Credential>
  
  // Credential management
  getCredentials(userId: string): Promise<Credential[]>
  getCredential(credentialId: string): Promise<Credential>
  
  // Verification
  verifyCredential(credentialId: string, verificationCode: string): Promise<VerificationResult>
  getPublicCredential(credentialId: string): Promise<PublicCredential>
  
  // Sharing
  generateShareableLink(credentialId: string): Promise<string>
}

interface Achievement {
  type: 'course_completion' | 'skill_validation' | 'assessment_pass' | 'milestone'
  title: string
  description: string
  skillsValidated: string[]
  metadata: Record<string, any>
}

interface Credential {
  credentialId: string
  userId: string
  achievement: Achievement
  issueDate: Date
  expiryDate?: Date
  verificationCode: string
  certificateUrl: string
  blockchainHash?: string // for tamper-proof verification
}

interface VerificationResult {
  valid: boolean
  credential?: PublicCredential
  issueDate?: Date
  verificationTimestamp: Date
}

interface PublicCredential {
  credentialId: string
  recipientName: string
  achievement: Achievement
  issueDate: Date
  issuerName: string
  verificationCode: string
}
```

**Implementation:**
- **Certificate Generation**: PDF generation with unique QR codes
- **Verification**: Cryptographic signatures or blockchain-based verification
- **Storage**: Tamper-proof storage with audit trails

**Data Storage:**
- PostgreSQL for credential metadata
- S3 for certificate PDFs
- Optional: Blockchain for immutable credential records

### 10. Search Service

**Responsibilities:**
- Index all searchable content
- Provide full-text search capabilities
- Support filtering and faceted search
- Rank results by relevance and personalization

**Key Interfaces:**

```typescript
interface SearchService {
  // Search operations
  search(query: SearchQuery): Promise<SearchResults>
  searchWithFilters(query: string, filters: SearchFilters): Promise<SearchResults>
  
  // Indexing
  indexContent(content: SearchableContent): Promise<void>
  updateIndex(contentId: string, updates: Partial<SearchableContent>): Promise<void>
  deleteFromIndex(contentId: string): Promise<void>
  
  // Suggestions
  getSuggestions(partialQuery: string): Promise<string[]>
  getRelatedContent(contentId: string): Promise<SearchResults>
}

interface SearchFilters {
  contentType?: string[]
  difficulty?: string[]
  category?: string[]
  language?: string[]
  duration?: { min: number; max: number }
}

interface SearchResults {
  results: SearchResult[]
  total: number
  facets: Facet[]
  suggestions?: string[]
}

interface SearchResult {
  contentId: string
  title: string
  description: string
  type: string
  relevanceScore: number
  highlights: string[]
  inLearningPath: boolean
}
```

**Implementation:**
- **Search Engine**: Elasticsearch or OpenSearch
- **Indexing Strategy**: Real-time indexing with bulk updates
- **Ranking**: BM25 + personalization factors
- **Semantic Search**: Vector embeddings for semantic similarity

**Data Storage:**
- Elasticsearch/OpenSearch for search index
- Redis for search result caching

## Data Models

### User and Profile Models

```typescript
// User account
interface User {
  userId: string // UUID
  email: string // unique, indexed
  passwordHash: string
  name: string
  role: 'student' | 'developer' | 'job_seeker'
  institution?: string
  emailVerified: boolean
  createdAt: Date
  updatedAt: Date
  lastLoginAt: Date
}

// Skill profile
interface SkillProfile {
  userId: string // foreign key to User
  skills: Skill[]
  completedContentIds: string[]
  assessmentHistory: AssessmentScore[]
  validatedSkills: ValidatedSkill[]
  proficiencyMap: Map<string, ProficiencyLevel>
  totalTimeSpent: number
  currentStreak: number
  updatedAt: Date
}

interface Skill {
  skillId: string
  skillName: string
  category: string
  level: ProficiencyLevel
  progress: number // 0-100
  lastPracticedAt: Date
}

interface ValidatedSkill {
  skillId: string
  validationId: string
  proficiencyLevel: ProficiencyLevel
  validatedAt: Date
  expiresAt?: Date
}
```

### Learning Path Models

```typescript
interface LearningPath {
  pathId: string // UUID
  userId: string // foreign key
  goals: LearningGoals
  activities: LearningActivity[]
  currentActivityIndex: number
  progress: number // 0-100
  estimatedCompletionDate: Date
  createdAt: Date
  updatedAt: Date
  status: 'active' | 'completed' | 'paused'
}

interface LearningActivity {
  activityId: string
  type: 'content' | 'practice' | 'assessment' | 'project'
  contentId: string
  title: string
  description: string
  estimatedTime: number // minutes
  prerequisites: string[]
  completed: boolean
  completedAt?: Date
  score?: number
  order: number
}
```

### Content Models

```typescript
interface LearningContent {
  contentId: string // UUID
  title: string
  description: string
  type: 'video' | 'text' | 'interactive' | 'external_link'
  category: string
  subcategory?: string
  difficulty: 'beginner' | 'intermediate' | 'advanced'
  duration: number // minutes
  prerequisites: string[]
  learningObjectives: string[]
  skills: string[]
  contentUrl: string
  thumbnailUrl?: string
  metadata: ContentMetadata
  viewCount: number
  rating: number
  createdAt: Date
  updatedAt: Date
  published: boolean
}

interface ContentMetadata {
  author?: string
  language: string
  tags: string[]
  version: string
  lastReviewedAt?: Date
}
```

### Assessment Models

```typescript
interface Assessment {
  assessmentId: string // UUID
  title: string
  description: string
  type: 'quiz' | 'coding' | 'project'
  questions: Question[]
  duration: number // minutes
  passingScore: number
  difficulty: 'beginner' | 'intermediate' | 'advanced'
  skillsAssessed: string[]
  createdAt: Date
  updatedAt: Date
}

interface AssessmentSession {
  sessionId: string // UUID
  userId: string
  assessmentId: string
  startedAt: Date
  completedAt?: Date
  responses: Map<string, Response>
  score?: number
  passed?: boolean
  timeSpent: number
  status: 'in_progress' | 'completed' | 'abandoned'
}

interface AssessmentResult {
  resultId: string // UUID
  sessionId: string
  userId: string
  assessmentId: string
  score: number
  maxScore: number
  passed: boolean
  completedAt: Date
  timeSpent: number
  questionResults: QuestionResult[]
  feedback: Feedback
}
```

### Credential Models

```typescript
interface Credential {
  credentialId: string // UUID
  userId: string
  achievementType: 'course_completion' | 'skill_validation' | 'assessment_pass' | 'milestone'
  title: string
  description: string
  skillsValidated: string[]
  issueDate: Date
  expiryDate?: Date
  verificationCode: string // unique hash
  certificateUrl: string
  metadata: Record<string, any>
  blockchainHash?: string
  revoked: boolean
  createdAt: Date
}
```

### Progress Models

```typescript
interface ProgressRecord {
  recordId: string // UUID
  userId: string
  activityType: 'content_view' | 'practice_complete' | 'assessment_complete' | 'project_submit'
  activityId: string
  timestamp: Date
  duration: number // minutes
  outcome: 'success' | 'failure' | 'partial' | 'in_progress'
  score?: number
  metadata: Record<string, any>
}

interface ProgressSnapshot {
  snapshotId: string // UUID
  userId: string
  date: Date
  totalActivitiesCompleted: number
  totalTimeSpent: number
  skillsAcquired: number
  assessmentsPassed: number
  currentStreak: number
  skillProgressMap: Map<string, number>
}
```

### Database Schema Considerations

**PostgreSQL Tables:**
- users
- skill_profiles
- learning_paths
- learning_activities
- assessment_sessions
- assessment_results
- credentials
- progress_records
- progress_snapshots

**MongoDB Collections:**
- learning_content
- assessments
- code_submissions
- validation_reports

**Indexes:**
- User email (unique)
- Learning path userId
- Assessment session userId + status
- Progress records userId + timestamp
- Credential verificationCode (unique)

**Relationships:**
- One-to-One: User ↔ SkillProfile
- One-to-Many: User ↔ LearningPaths
- One-to-Many: User ↔ Credentials
- One-to-Many: User ↔ ProgressRecords
- Many-to-Many: LearningPath ↔ LearningContent (through activities)

