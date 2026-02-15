# Design Document

## Overview

The GramAI platform is designed as a cloud-native, microservices-based system optimized for low-bandwidth, mobile-first access. The architecture prioritizes offline-first capabilities, progressive enhancement, and multilingual AI-powered interactions. The system integrates with external government and NGO portals while maintaining data sovereignty and privacy compliance.

### Design Principles

1. **Mobile-First**: All interfaces designed for small screens and touch interaction
2. **Offline-First**: Core functionality available without constant connectivity
3. **Progressive Enhancement**: Basic features work everywhere, enhanced features where supported
4. **Accessibility by Default**: Voice, visual, and literacy accommodations built into every component
5. **Bandwidth Conscious**: Aggressive caching, compression, and lazy loading
6. **Privacy Preserving**: Minimal data collection, encryption everywhere, user control

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Mobile Web   │  │ Progressive  │  │ Admin Web    │      │
│  │ (Citizen)    │  │ Web App      │  │ Dashboard    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway Layer                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Rate Limiting │ Auth │ Routing │ Compression        │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   AI Service │   │  Core API    │   │ Integration  │
│              │   │  Service     │   │  Service     │
│ - NLU        │   │ - User Mgmt  │   │ - Gov Portal │
│ - STT/TTS    │   │ - Content    │   │ - NGO APIs   │
│ - Recommend  │   │ - Search     │   │ - Scraping   │
│ - Summarize  │   │ - Analytics  │   │ - Sync Jobs  │
└──────────────┘   └──────────────┘   └──────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     Data Layer                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Primary  │  │  Cache   │  │  Search  │  │  Queue   │   │
│  │   DB     │  │  (Redis) │  │ (Elastic)│  │ (Redis)  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- Framework: React with Next.js for SSR and static generation
- PWA: Service Workers for offline functionality
- State Management: React Context + Local Storage
- UI Library: Tailwind CSS for responsive design
- Voice: Web Speech API with fallback to cloud STT/TTS

**Backend:**
- Runtime: Node.js with Express
- API: RESTful with GraphQL for complex queries
- Authentication: JWT with optional OTP via Twilio/similar
- File Storage: S3-compatible object storage

**AI Layer:**
- NLU: Hugging Face Transformers (multilingual models)
- STT/TTS: Google Cloud Speech API or Azure Cognitive Services
- Recommendation: Custom ML model using TensorFlow
- Summarization: Fine-tuned BART or mBART for multilingual support

**Data:**
- Primary Database: PostgreSQL with PostGIS for location data
- Cache: Redis for session and frequently accessed data
- Search: Elasticsearch for full-text search in multiple languages
- Queue: Redis Queue for async jobs

**Infrastructure:**
- Container Orchestration: Kubernetes
- CDN: CloudFlare for static assets and edge caching
- Monitoring: Prometheus + Grafana
- Logging: ELK Stack

## Components and Interfaces

### 1. Client Applications

#### Mobile Web Application

**Purpose:** Primary interface for Citizen Users on mobile devices

**Key Features:**
- Responsive design (320px minimum width)
- Voice and text input modes
- Offline content viewing
- Progressive Web App capabilities
- Service Worker for caching and background sync

**Interface Components:**
- Voice Input Button: Large, accessible button for voice activation
- Language Selector: Dropdown with flag icons for language selection
- Navigation: Bottom tab bar with icons (Home, Search, Profile, Saved)
- Content Cards: Large touch targets with icon-based navigation
- Accessibility Controls: Font size adjuster, high contrast mode toggle

#### Admin Dashboard

**Purpose:** Management interface for Administrators, NGO Partners, and Government Officers

**Key Features:**
- Content management (CRUD for schemes, jobs, education programs)
- User analytics and reporting
- System health monitoring
- Integration status dashboard
- Role-based access control

### 2. API Gateway

**Purpose:** Single entry point for all client requests

**Responsibilities:**
- Request routing to appropriate microservices
- Authentication and authorization
- Rate limiting (100 req/sec per user)
- Request/response compression
- API versioning
- CORS handling

**Endpoints:**
```
/api/v1/auth/*          - Authentication endpoints
/api/v1/users/*         - User management
/api/v1/schemes/*       - Government schemes
/api/v1/jobs/*          - Job opportunities
/api/v1/education/*     - Educational programs
/api/v1/market/*        - Market information
/api/v1/ai/*            - AI service endpoints
/api/v1/analytics/*     - Analytics and reporting
```

### 3. Core API Service

**Purpose:** Business logic and data management

**Modules:**

**User Management Module:**
- User registration (with/without OTP)
- Profile CRUD operations
- Preference management
- Session management
- Data encryption (AES-256)

**Content Management Module:**
- Scheme catalog management
- Job listing management
- Education program management
- Market data management
- Document template storage
- Content versioning

**Search Module:**
- Full-text search across all content types
- Multilingual search support
- Faceted filtering (location, category, eligibility)
- Search result ranking
- Query suggestion and autocomplete

**Eligibility Checker Module:**
- Rule engine for eligibility criteria
- User profile matching
- Qualification status calculation
- Alternative recommendation generation
- Explanation generation for rejections

**Analytics Module:**
- User activity tracking
- Engagement metrics calculation
- Geographic distribution analysis
- Report generation (CSV, PDF)
- Real-time dashboard data aggregation

### 4. AI Service

**Purpose:** Natural language processing and intelligent features

**Modules:**

**Natural Language Understanding (NLU):**
- Intent classification (20+ intents)
- Entity extraction (location, age, occupation, etc.)
- Multilingual support (5+ languages)
- Spelling correction and normalization
- Colloquial expression handling

**Speech Processing:**
- Speech-to-Text conversion (<3 seconds)
- Text-to-Speech synthesis (<2 seconds)
- Language detection
- Audio quality enhancement
- Noise reduction

**Conversation Management:**
- Context tracking within sessions
- Conversation history storage
- Follow-up question interpretation
- Topic change detection
- Clarification request generation

**Recommendation Engine:**
- User profile analysis
- Collaborative filtering
- Content-based filtering
- Hybrid recommendation approach
- Relevance scoring and ranking
- Explanation generation

**Summarization Engine:**
- Extractive summarization for long content
- Abstractive summarization using mBART
- Key information highlighting
- Simple language transformation
- Multilingual summary generation

### 5. Integration Service

**Purpose:** External system connectivity and data synchronization

**Modules:**

**API Integration Module:**
- REST API client with retry logic
- Authentication handling (OAuth, API keys)
- Rate limit compliance
- Response caching
- Error handling and fallback

**Web Scraping Module:**
- Headless browser automation (Puppeteer)
- HTML parsing and data extraction
- Change detection
- Scheduled scraping jobs
- Anti-bot detection handling

**Synchronization Module:**
- Daily sync scheduling
- Incremental update detection
- Conflict resolution
- Data validation and normalization
- Sync status tracking and logging

**Data Transformation Module:**
- Format standardization
- Field mapping
- Data enrichment
- Quality validation
- Duplicate detection

## Data Models

### User

```typescript
interface User {
  id: string;
  phoneNumber?: string;  // Optional for guest users
  isVerified: boolean;
  profile: UserProfile;
  preferences: UserPreferences;
  createdAt: Date;
  updatedAt: Date;
}

interface UserProfile {
  name?: string;
  age?: number;
  gender?: string;
  location: {
    district: string;
    state: string;
    pincode?: string;
    coordinates?: [number, number];  // [lat, lon]
  };
  occupation?: string;
  education?: string;
  income?: string;
  category?: string;  // SC/ST/OBC/General
  languages: string[];
}

interface UserPreferences {
  primaryLanguage: string;
  voiceEnabled: boolean;
  fontSize: 'small' | 'medium' | 'large';
  highContrast: boolean;
  notifications: boolean;
}
```

### Scheme

```typescript
interface Scheme {
  id: string;
  title: Record<string, string>;  // Multilingual titles
  description: Record<string, string>;
  summary: Record<string, string>;
  category: string;
  eligibilityCriteria: EligibilityCriteria[];
  benefits: string[];
  requiredDocuments: Document[];
  applicationProcess: Step[];
  deadline?: Date;
  contactInfo: ContactInfo;
  externalUrl?: string;
  source: string;  // Portal name
  lastSynced: Date;
  isActive: boolean;
}

interface EligibilityCriteria {
  field: string;  // age, income, location, etc.
  operator: 'eq' | 'gt' | 'lt' | 'gte' | 'lte' | 'in' | 'contains';
  value: any;
  description: Record<string, string>;
}

interface Document {
  name: Record<string, string>;
  description: Record<string, string>;
  sampleUrl?: string;
  obtainmentInstructions: Record<string, string>;
}

interface Step {
  order: number;
  title: Record<string, string>;
  description: Record<string, string>;
  estimatedTime?: string;
}
```

### Job

```typescript
interface Job {
  id: string;
  title: Record<string, string>;
  description: Record<string, string>;
  employer: string;
  location: {
    district: string;
    state: string;
    isRemote: boolean;
  };
  sector: string;
  skillLevel: 'entry' | 'intermediate' | 'advanced';
  requiredSkills: string[];
  salary?: {
    min: number;
    max: number;
    currency: string;
  };
  applicationInstructions: Record<string, string>;
  contactInfo: ContactInfo;
  deadline?: Date;
  source: string;
  postedDate: Date;
  isActive: boolean;
}
```

### EducationProgram

```typescript
interface EducationProgram {
  id: string;
  title: Record<string, string>;
  description: Record<string, string>;
  provider: string;
  subject: string;
  level: 'primary' | 'secondary' | 'higher' | 'vocational';
  deliveryMode: 'online' | 'offline' | 'hybrid';
  duration: string;
  cost: {
    amount: number;
    currency: string;
    scholarshipsAvailable: boolean;
  };
  enrollmentRequirements: string[];
  contactInfo: ContactInfo;
  startDate?: Date;
  source: string;
  isActive: boolean;
}
```

### MarketData

```typescript
interface MarketData {
  id: string;
  commodity: string;
  price: {
    amount: number;
    unit: string;
    currency: string;
  };
  market: {
    name: string;
    location: {
      district: string;
      state: string;
      coordinates: [number, number];
    };
    operatingHours: string;
  };
  date: Date;
  source: string;
}
```

### Conversation

```typescript
interface Conversation {
  id: string;
  userId: string;
  messages: Message[];
  context: ConversationContext;
  startedAt: Date;
  lastActivityAt: Date;
}

interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  language: string;
  isVoice: boolean;
  timestamp: Date;
  intent?: string;
  entities?: Record<string, any>;
}

interface ConversationContext {
  currentTopic?: string;
  userProfile?: Partial<UserProfile>;
  referencedSchemes: string[];
  referencedJobs: string[];
  lastIntent?: string;
}
```

### SavedItem

```typescript
interface SavedItem {
  id: string;
  userId: string;
  itemType: 'scheme' | 'job' | 'education';
  itemId: string;
  notes?: string;
  savedAt: Date;
}
```

## Error Handling

### Error Categories

1. **Client Errors (4xx)**
   - 400 Bad Request: Invalid input data
   - 401 Unauthorized: Missing or invalid authentication
   - 403 Forbidden: Insufficient permissions
   - 404 Not Found: Resource doesn't exist
   - 429 Too Many Requests: Rate limit exceeded

2. **Server Errors (5xx)**
   - 500 Internal Server Error: Unexpected server error
   - 502 Bad Gateway: External service unavailable
   - 503 Service Unavailable: Temporary overload or maintenance
   - 504 Gateway Timeout: External service timeout

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: Record<string, string>;  // Multilingual messages
    details?: any;
    timestamp: Date;
    requestId: string;
  };
}
```

### Retry Strategy

- **Network Errors**: Exponential backoff (1s, 2s, 4s, 8s)
- **Rate Limits**: Wait for retry-after header duration
- **Timeouts**: 3 retries with 5s timeout each
- **External API Failures**: Fallback to cached data with staleness indicator

### Graceful Degradation

1. **AI Service Unavailable**: Fall back to keyword-based search
2. **STT/TTS Unavailable**: Disable voice features, show text-only mode
3. **External Portal Down**: Use cached data with last-sync timestamp
4. **Database Slow**: Serve from cache, queue writes
5. **Search Service Down**: Use database full-text search

## Testing Strategy

### Unit Testing

**Scope:** Individual functions and components

**Tools:** Jest, React Testing Library

**Coverage Target:** 80% code coverage

**Focus Areas:**
- Eligibility checker logic
- Data transformation functions
- Validation functions
- UI component rendering
- State management

### Integration Testing

**Scope:** Service-to-service interactions

**Tools:** Jest, Supertest

**Focus Areas:**
- API endpoint functionality
- Database operations
- External API integration
- Authentication flows
- Cache behavior

### End-to-End Testing

**Scope:** Complete user workflows

**Tools:** Playwright, Cypress

**Focus Areas:**
- User registration and login
- Scheme search and eligibility check
- Voice interaction flow
- Offline functionality
- Multi-language support

### Performance Testing

**Scope:** System performance under load

**Tools:** k6, Apache JMeter

**Metrics:**
- Response time under normal load (<3s)
- Response time under 50% increased load (<5s)
- Concurrent user capacity (10,000+)
- API throughput (100+ req/sec)
- Database query performance

### Accessibility Testing

**Scope:** WCAG compliance and usability

**Tools:** axe-core, WAVE, manual testing

**Focus Areas:**
- Screen reader compatibility
- Keyboard navigation
- Color contrast ratios
- Font size adjustability
- Voice interface usability

### Security Testing

**Scope:** Vulnerability assessment

**Tools:** OWASP ZAP, npm audit

**Focus Areas:**
- SQL injection prevention
- XSS prevention
- CSRF protection
- Authentication security
- Data encryption
- API security

## Performance Optimization

### Frontend Optimization

1. **Code Splitting**: Lazy load routes and heavy components
2. **Image Optimization**: WebP format, responsive images, lazy loading
3. **Bundle Size**: Tree shaking, minification, compression
4. **Caching**: Service Worker caching strategy
5. **Critical CSS**: Inline critical styles, defer non-critical

### Backend Optimization

1. **Database Indexing**: Indexes on frequently queried fields
2. **Query Optimization**: N+1 query prevention, pagination
3. **Caching Strategy**:
   - User sessions: 30 minutes TTL
   - Scheme catalog: 1 hour TTL
   - Market data: 15 minutes TTL
   - Search results: 5 minutes TTL
4. **Connection Pooling**: Database and Redis connection pools
5. **Async Processing**: Queue long-running tasks

### Network Optimization

1. **Compression**: Gzip/Brotli for text responses
2. **CDN**: Static assets served from edge locations
3. **HTTP/2**: Multiplexing and server push
4. **Prefetching**: Predictive resource loading
5. **Adaptive Loading**: Serve different assets based on network speed

### Low-Connectivity Optimization

1. **Progressive Loading**: Show content as it loads
2. **Skeleton Screens**: Visual feedback during loading
3. **Reduced Payloads**: Minimal JSON responses in low-bandwidth mode
4. **Image Placeholders**: Low-quality image placeholders
5. **Offline Queue**: Queue actions for later sync

## Security Considerations

### Authentication and Authorization

1. **JWT Tokens**: Short-lived access tokens (15 min), refresh tokens (7 days)
2. **OTP Verification**: 6-digit codes, 5-minute expiry, 3 retry limit
3. **Role-Based Access Control**: Citizen, NGO Partner, Administrator, Government Officer
4. **Session Management**: Secure session storage, automatic timeout

### Data Protection

1. **Encryption at Rest**: AES-256 for sensitive data
2. **Encryption in Transit**: TLS 1.2+ for all connections
3. **Data Minimization**: Collect only necessary information
4. **Anonymization**: Remove PII from analytics data
5. **Right to Deletion**: User-initiated account and data deletion

### API Security

1. **Rate Limiting**: 100 requests per second per user
2. **Input Validation**: Strict schema validation on all inputs
3. **SQL Injection Prevention**: Parameterized queries
4. **XSS Prevention**: Content Security Policy, output encoding
5. **CSRF Protection**: CSRF tokens for state-changing operations

### Audit and Compliance

1. **Access Logging**: Log all access to personal data
2. **Audit Trail**: Track all administrative actions
3. **Compliance**: GDPR-like principles for data protection
4. **Security Monitoring**: Real-time threat detection
5. **Incident Response**: Documented procedures for security incidents

## Deployment Architecture

### Environment Strategy

1. **Development**: Local development with Docker Compose
2. **Staging**: Kubernetes cluster mirroring production
3. **Production**: Multi-region Kubernetes deployment

### CI/CD Pipeline

1. **Code Commit**: Trigger automated tests
2. **Build**: Docker image creation
3. **Test**: Run unit, integration, and E2E tests
4. **Security Scan**: Vulnerability scanning
5. **Deploy to Staging**: Automatic deployment
6. **Manual Approval**: Required for production
7. **Deploy to Production**: Blue-green deployment
8. **Smoke Tests**: Post-deployment validation
9. **Rollback**: Automatic on failure

### Monitoring and Observability

1. **Metrics**: Prometheus for system and application metrics
2. **Logging**: Centralized logging with ELK stack
3. **Tracing**: Distributed tracing with Jaeger
4. **Alerting**: PagerDuty for critical alerts
5. **Dashboards**: Grafana for visualization

### Disaster Recovery

1. **Database Backups**: Daily full backups, hourly incremental
2. **Backup Retention**: 30 days
3. **Recovery Time Objective (RTO)**: 4 hours
4. **Recovery Point Objective (RPO)**: 1 hour
5. **Failover**: Automatic failover to secondary region

## Scalability Strategy

### Horizontal Scaling

1. **Stateless Services**: All services designed to scale horizontally
2. **Load Balancing**: Round-robin with health checks
3. **Auto-Scaling**: CPU and memory-based scaling rules
4. **Database Read Replicas**: Scale read operations

### Vertical Scaling

1. **Database**: Upgrade instance size as needed
2. **Cache**: Increase Redis memory allocation
3. **AI Service**: GPU instances for ML inference

### Data Partitioning

1. **User Data**: Partition by user ID hash
2. **Content Data**: Partition by region/state
3. **Time-Series Data**: Partition by date range

### Caching Strategy

1. **L1 Cache**: In-memory application cache
2. **L2 Cache**: Redis distributed cache
3. **L3 Cache**: CDN edge cache
4. **Cache Invalidation**: Event-driven invalidation

## Internationalization (i18n)

### Language Support

**Initial Languages:**
1. Hindi
2. English
3. Bengali
4. Tamil
5. Telugu

**Future Languages:** Marathi, Gujarati, Kannada, Malayalam, Punjabi

### Implementation Approach

1. **Content Storage**: All user-facing content stored in multiple languages
2. **Translation Management**: Admin interface for content translation
3. **Language Detection**: Automatic detection from browser/device settings
4. **Fallback Strategy**: English as fallback for missing translations
5. **RTL Support**: Prepared for right-to-left languages

### AI Model Considerations

1. **Multilingual Models**: Use mBERT, XLM-R for NLU
2. **Language-Specific Models**: Fine-tuned models for each language
3. **Code-Switching**: Handle mixed-language input
4. **Transliteration**: Support for romanized local language input

## Offline Functionality

### Service Worker Strategy

1. **Cache-First**: Static assets (JS, CSS, images)
2. **Network-First**: Dynamic content with cache fallback
3. **Background Sync**: Queue failed requests for retry
4. **Periodic Sync**: Update cached content when online

### Offline Capabilities

1. **View Cached Content**: Access previously viewed schemes, jobs, education programs
2. **Save for Later**: Mark items for offline viewing
3. **Form Filling**: Complete forms offline, submit when online
4. **Voice Recording**: Record voice queries offline, process when online

### Sync Strategy

1. **Conflict Resolution**: Last-write-wins for user data
2. **Sync Indicators**: Visual feedback on sync status
3. **Bandwidth Awareness**: Defer large syncs on slow connections
4. **Selective Sync**: User control over what to sync

## Integration Patterns

### Government Portal Integration

**Approach:** API-first with web scraping fallback

**Data Sources:**
- National Portal of India
- State government portals
- Ministry-specific portals
- Public dataset repositories

**Sync Frequency:** Daily at off-peak hours

**Data Validation:**
- Schema validation
- Duplicate detection
- Freshness checks
- Quality scoring

### NGO Database Integration

**Approach:** Partner API integration

**Authentication:** OAuth 2.0 or API keys

**Data Exchange:**
- Job postings
- Educational programs
- Community resources
- Event information

**Approval Workflow:** Admin review before publication

### Public Dataset Integration

**Sources:**
- Open Government Data Platform
- Agricultural market data
- Weather data
- Census data

**Format Support:** JSON, CSV, XML

**Update Frequency:** Varies by dataset (hourly to monthly)

## Future Considerations

### Scalability Enhancements

1. **Microservices Decomposition**: Further split services as needed
2. **Event-Driven Architecture**: Migrate to event sourcing for better scalability
3. **GraphQL Federation**: Unified API across microservices
4. **Edge Computing**: Process AI inference at edge for lower latency

### Feature Enhancements

1. **Video Content**: Support for video-based guidance
2. **Document Upload**: Allow users to upload documents for verification
3. **Payment Integration**: In-app payment for application fees
4. **Community Features**: Forums, peer support, success stories
5. **Gamification**: Badges and rewards for engagement

### AI Improvements

1. **Continuous Learning**: Feedback loop for model improvement
2. **Personalization**: Deep learning for better recommendations
3. **Predictive Analytics**: Forecast scheme demand and user needs
4. **Sentiment Analysis**: Understand user satisfaction from interactions
5. **Multi-Modal AI**: Combine text, voice, and image understanding
