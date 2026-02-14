# Design Document: Arth Sakhi

## Overview

Arth Sakhi is a mobile-first financial literacy application designed to democratize financial planning for young Indians aged 20-28. The system transforms complex financial planning into an accessible, AI-powered experience through a simple 6-input form that generates personalized financial roadmaps.

The architecture follows a microservices pattern with AI-powered recommendation engine at its core, leveraging Google's Gemini 3 Pro for contextual financial advice tailored to the Indian market. The system emphasizes simplicity, security, and cultural relevance while providing actionable financial guidance.

Key design principles:
- **Simplicity First**: Minimal input requirements for maximum output value
- **AI-Powered Personalization**: Context-aware recommendations using Gemini 3 Pro
- **Indian Market Focus**: Localized investment instruments, government schemes, and cultural considerations
- **Progressive Disclosure**: Start simple, reveal complexity as users grow
- **Multi-language Support**: Native support for English, Hindi, and Marathi

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        MA[Mobile App]
        WA[Web App]
    end
    
    subgraph "API Gateway"
        AG[API Gateway<br/>Rate Limiting, Auth]
    end
    
    subgraph "Core Services"
        US[User Service]
        PS[Profile Service]
        RS[Recommendation Service]
        LS[Learning Service]
        NS[Notification Service]
    end
    
    subgraph "AI Layer"
        GE[Gemini Engine]
        RE[Rule Engine]
        PE[Personalization Engine]
    end
    
    subgraph "Data Layer"
        UD[(User Database)]
        CD[(Content Database)]
        RD[(Redis Cache)]
    end
    
    subgraph "External Services"
        GA[Gemini API]
        MS[Market Data Service]
        GS[Government Schemes API]
        SA[Scam Alert Service]
    end
    
    MA --> AG
    WA --> AG
    AG --> US
    AG --> PS
    AG --> RS
    AG --> LS
    AG --> NS
    
    RS --> GE
    RS --> RE
    RS --> PE
    
    GE --> GA
    RS --> MS
    LS --> GS
    NS --> SA
    
    US --> UD
    PS --> UD
    LS --> CD
    RS --> RD
```

### Service Architecture

**API Gateway Layer**
- Authentication and authorization
- Rate limiting and throttling
- Request routing and load balancing
- API versioning and documentation

**Core Services**
- **User Service**: Authentication, profile management, session handling
- **Profile Service**: Financial profile creation, validation, and updates
- **Recommendation Service**: AI-powered financial advice generation
- **Learning Service**: Educational content delivery and progress tracking
- **Notification Service**: Alerts, reminders, and scheme notifications

**AI Layer**
- **Gemini Engine**: Natural language processing and recommendation generation
- **Rule Engine**: Business logic for financial calculations and validations
- **Personalization Engine**: User behavior analysis and content customization

## Components and Interfaces

### Core Components

#### 1. Profile Management Component

**Purpose**: Handles user financial profile creation and management

**Key Classes**:
```typescript
interface UserProfile {
  userId: string;
  age: number;
  monthlyIncome: number;
  monthlyExpenses: number;
  location: Location;
  riskAppetite: RiskLevel;
  financialGoals: Goal[];
  language: Language;
  createdAt: Date;
  updatedAt: Date;
}

interface Location {
  city: string;
  state: string;
  tier: CityTier; // Tier 1, 2, 3
}

enum RiskLevel {
  CONSERVATIVE = "conservative",
  MODERATE = "moderate",
  AGGRESSIVE = "aggressive"
}
```

**Interfaces**:
- `ProfileService.createProfile(profileData: UserProfile): Promise<ProfileResult>`
- `ProfileService.updateProfile(userId: string, updates: Partial<UserProfile>): Promise<ProfileResult>`
- `ProfileService.validateProfile(profile: UserProfile): ValidationResult`

#### 2. AI Recommendation Engine

**Purpose**: Generates personalized financial recommendations using Gemini AI

**Key Classes**:
```typescript
interface RecommendationRequest {
  userProfile: UserProfile;
  context: RecommendationContext;
  language: Language;
}

interface FinancialRoadmap {
  emergencyFund: EmergencyFundPlan;
  savingsTargets: SavingsTarget[];
  investmentRecommendations: InvestmentRecommendation[];
  insuranceRecommendations: InsuranceRecommendation[];
  actionItems: ActionItem[];
  riskWarnings: RiskWarning[];
}

interface InvestmentRecommendation {
  instrument: InvestmentInstrument;
  monthlyAmount: number;
  expectedReturns: number;
  riskLevel: RiskLevel;
  reasoning: string;
  priority: Priority;
}
```

**Interfaces**:
- `RecommendationEngine.generateRoadmap(request: RecommendationRequest): Promise<FinancialRoadmap>`
- `RecommendationEngine.updateRecommendations(userId: string, changes: ProfileChanges): Promise<FinancialRoadmap>`

#### 3. Learning Management Component

**Purpose**: Delivers educational content and tracks learning progress

**Key Classes**:
```typescript
interface LearningCard {
  id: string;
  title: string;
  content: string;
  difficulty: DifficultyLevel;
  category: FinancialCategory;
  language: Language;
  estimatedReadTime: number;
  relatedActions: ActionItem[];
}

interface ChatbotService {
  processQuery(query: string, userId: string, language: Language): Promise<ChatbotResponse>;
  getContextualHelp(topic: FinancialTopic, userProfile: UserProfile): Promise<HelpContent>;
}
```

#### 4. Government Schemes Integration

**Purpose**: Matches users with eligible government financial schemes

**Key Classes**:
```typescript
interface GovernmentScheme {
  id: string;
  name: string;
  description: string;
  eligibilityCriteria: EligibilityCriteria;
  benefits: SchemeBenefit[];
  applicationLink: string;
  deadline?: Date;
  targetAudience: string[];
}

interface EligibilityMatcher {
  findEligibleSchemes(userProfile: UserProfile): Promise<GovernmentScheme[]>;
  checkEligibility(scheme: GovernmentScheme, profile: UserProfile): boolean;
}
```

#### 5. Security and Safety Component

**Purpose**: Protects users from financial scams and ensures data security

**Key Classes**:
```typescript
interface ScamDetector {
  analyzeQuery(query: string): Promise<ScamRisk>;
  getScamAlerts(userLocation: Location): Promise<ScamAlert[]>;
  validateInvestmentScheme(schemeName: string): Promise<ValidationResult>;
}

interface SecurityManager {
  encryptSensitiveData(data: any): string;
  validateSession(sessionToken: string): Promise<SessionValidation>;
  enforceDataRetention(userId: string): Promise<void>;
}
```

### API Interfaces

#### REST API Endpoints

**Profile Management**
- `POST /api/v1/profiles` - Create user profile
- `GET /api/v1/profiles/{userId}` - Get user profile
- `PUT /api/v1/profiles/{userId}` - Update user profile
- `DELETE /api/v1/profiles/{userId}` - Delete user profile

**Recommendations**
- `POST /api/v1/recommendations/generate` - Generate financial roadmap
- `GET /api/v1/recommendations/{userId}` - Get existing recommendations
- `PUT /api/v1/recommendations/{userId}/refresh` - Refresh recommendations

**Learning**
- `GET /api/v1/learning/cards` - Get learning cards
- `POST /api/v1/learning/chatbot` - Chat with AI assistant
- `GET /api/v1/learning/progress/{userId}` - Get learning progress

**Government Schemes**
- `GET /api/v1/schemes/eligible/{userId}` - Get eligible schemes
- `GET /api/v1/schemes/search` - Search schemes by criteria

## Data Models

### User and Profile Data

```typescript
// Core user entity
interface User {
  id: string;
  email: string;
  phoneNumber?: string;
  hashedPassword: string;
  emailVerified: boolean;
  preferredLanguage: Language;
  createdAt: Date;
  lastLoginAt: Date;
  isActive: boolean;
}

// Financial profile
interface UserProfile {
  userId: string;
  personalInfo: {
    age: number;
    location: Location;
    occupation?: string;
  };
  financialInfo: {
    monthlyIncome: number;
    monthlyExpenses: number;
    existingSavings?: number;
    existingInvestments?: Investment[];
    existingLoans?: Loan[];
  };
  preferences: {
    riskAppetite: RiskLevel;
    financialGoals: Goal[];
    investmentHorizon: TimeHorizon;
  };
  metadata: {
    profileCompleteness: number;
    lastUpdated: Date;
    version: number;
  };
}
```

### Recommendation Data

```typescript
interface FinancialRoadmap {
  id: string;
  userId: string;
  generatedAt: Date;
  validUntil: Date;
  
  emergencyFund: {
    targetAmount: number;
    currentAmount: number;
    monthlyContribution: number;
    timeToTarget: number; // months
  };
  
  savingsTargets: SavingsTarget[];
  investments: InvestmentRecommendation[];
  insurance: InsuranceRecommendation[];
  
  actionItems: ActionItem[];
  riskWarnings: RiskWarning[];
  
  metadata: {
    confidenceScore: number;
    aiModel: string;
    generationContext: RecommendationContext;
  };
}

interface InvestmentRecommendation {
  instrument: InvestmentInstrument;
  provider: string;
  monthlyAmount: number;
  expectedAnnualReturn: number;
  riskLevel: RiskLevel;
  lockInPeriod?: number;
  taxBenefits?: TaxBenefit[];
  reasoning: string;
  priority: Priority;
  minimumAmount: number;
  fees: Fee[];
}
```

### Learning and Content Data

```typescript
interface LearningCard {
  id: string;
  title: string;
  summary: string;
  content: string;
  category: FinancialCategory;
  difficulty: DifficultyLevel;
  estimatedReadTime: number;
  
  // Multilingual support
  translations: {
    [key in Language]: {
      title: string;
      summary: string;
      content: string;
    };
  };
  
  // Learning metadata
  prerequisites: string[];
  relatedCards: string[];
  actionItems: ActionItem[];
  
  // Analytics
  viewCount: number;
  averageRating: number;
  completionRate: number;
}

interface UserLearningProgress {
  userId: string;
  completedCards: string[];
  currentStreak: number;
  totalReadingTime: number;
  knowledgeLevel: KnowledgeLevel;
  strongAreas: FinancialCategory[];
  improvementAreas: FinancialCategory[];
  lastActivity: Date;
}
```

### Government Schemes Data

```typescript
interface GovernmentScheme {
  id: string;
  name: string;
  description: string;
  category: SchemeCategory;
  
  eligibility: {
    ageRange: { min: number; max: number };
    incomeRange?: { min: number; max: number };
    educationLevel?: EducationLevel[];
    location?: Location[];
    gender?: Gender;
    category?: SocialCategory[];
  };
  
  benefits: {
    type: BenefitType;
    amount?: number;
    description: string;
    duration?: number;
  }[];
  
  application: {
    process: string;
    documentsRequired: string[];
    applicationLink: string;
    deadline?: Date;
    processingTime: string;
  };
  
  // Multilingual support
  translations: {
    [key in Language]: {
      name: string;
      description: string;
      benefits: string;
    };
  };
  
  metadata: {
    lastUpdated: Date;
    source: string;
    isActive: boolean;
    popularity: number;
  };
}
```

### Security and Audit Data

```typescript
interface UserSession {
  sessionId: string;
  userId: string;
  deviceInfo: DeviceInfo;
  ipAddress: string;
  createdAt: Date;
  expiresAt: Date;
  isActive: boolean;
  lastActivity: Date;
}

interface AuditLog {
  id: string;
  userId: string;
  action: AuditAction;
  resource: string;
  timestamp: Date;
  ipAddress: string;
  userAgent: string;
  success: boolean;
  errorMessage?: string;
}

interface ScamAlert {
  id: string;
  title: string;
  description: string;
  category: ScamCategory;
  severity: AlertSeverity;
  affectedRegions: Location[];
  reportedDate: Date;
  isActive: boolean;
  
  // Multilingual support
  translations: {
    [key in Language]: {
      title: string;
      description: string;
      preventionTips: string[];
    };
  };
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following properties ensure the correctness of Arth Sakhi's core functionality:

### Property 1: Complete Profile Creation
*For any* valid combination of age, income, expenses, location, risk appetite, and financial goal inputs, the system should create a complete User_Profile with all required fields populated and properly validated.
**Validates: Requirements 1.1**

### Property 2: Timely Roadmap Generation
*For any* valid User_Profile, the AI_Engine should generate a personalized Financial_Roadmap within 30 seconds under normal system load.
**Validates: Requirements 1.2, 8.1**

### Property 3: Indian Financial Context Compliance
*For any* generated Financial_Roadmap, all recommended Investment_Instruments should be valid Indian financial products that comply with local regulations and are appropriate for the user's income bracket.
**Validates: Requirements 1.3, 1.5, 2.2**

### Property 4: Profile Update Reactivity
*For any* User_Profile update, the system should automatically regenerate the Financial_Roadmap to reflect the changes within the specified time limit.
**Validates: Requirements 1.4**

### Property 5: Emergency Fund Calculation
*For any* user's monthly expenses amount, the calculated Emergency_Fund target should be between 3-6 months of those expenses.
**Validates: Requirements 2.1**

### Property 6: Risk-Appropriate Investment Recommendations
*For any* user profile, investment recommendations should align with the user's risk appetite: conservative users should receive primarily RD/FD recommendations, while aggressive users should receive SIP/equity recommendations.
**Validates: Requirements 2.3, 2.4**

### Property 7: Savings Safety Limit
*For any* user's disposable income (income minus expenses), recommended monthly savings targets should never exceed 70% of that disposable income.
**Validates: Requirements 2.5**

### Property 8: Contextual Chatbot Responses
*For any* financial question asked by a user, the Chatbot should provide responses that are contextually relevant to the question and appropriate for young Indian professionals.
**Validates: Requirements 3.2**

### Property 9: Learning-Action Integration
*For any* educational content accessed by a user, the Action_Engine should suggest related investment or insurance actions that are relevant to the learning topic.
**Validates: Requirements 3.3**

### Property 10: Knowledge-Based Recommendation Updates
*For any* user who completes learning modules, subsequent Financial_Roadmap generations should reflect the user's increased knowledge level in the recommendations provided.
**Validates: Requirements 3.4**

### Property 11: Scheme Eligibility Matching
*For any* user profile that matches the eligibility criteria of government schemes, those applicable schemes should be highlighted in the user's recommendations.
**Validates: Requirements 4.2**

### Property 12: Complete Scheme Information
*For any* government scheme displayed to users, the system should provide complete information including application links and eligibility requirements.
**Validates: Requirements 4.3**

### Property 13: Comprehensive Safety Information
*For any* investment recommendation or financial advice provided, the system should include appropriate risk disclaimers and emphasize the importance of regulated financial institutions.
**Validates: Requirements 5.1, 5.4**

### Property 14: Scam Detection and Alerts
*For any* user search or query that contains keywords related to known financial scams, the system should display relevant Scam_Alerts to warn the user.
**Validates: Requirements 5.3**

### Property 15: Investment Limit Warnings
*For any* user attempt to invest amounts exceeding recommended limits based on their profile, the system should display appropriate warning messages.
**Validates: Requirements 5.5**

### Property 16: Multilingual Consistency
*For any* user-selected language preference (English, Hindi, or Marathi), all system content including Financial_Roadmaps, Learning_Cards, and Chatbot responses should be presented in that language consistently.
**Validates: Requirements 6.2, 6.3, 6.4, 6.5**

### Property 17: Data Encryption
*For any* sensitive financial data stored in the system, the data should be encrypted using appropriate encryption standards before storage.
**Validates: Requirements 7.2**

### Property 18: Session Timeout Management
*For any* user session, the system should automatically timeout and require re-authentication after 30 minutes of inactivity.
**Validates: Requirements 7.3**

### Property 19: Data Deletion Compliance
*For any* user request for data deletion, the system should permanently remove all personal information within 30 days of the request.
**Validates: Requirements 7.5**

### Property 20: Offline Content Availability
*For any* essential content when network connectivity is poor, the system should provide cached content for offline access without requiring network connectivity.
**Validates: Requirements 8.3**

## Error Handling

### Input Validation Errors
- **Invalid Profile Data**: When users provide invalid inputs (negative income, age outside range 20-28), the system should return specific validation errors with guidance for correction
- **Missing Required Fields**: When profile creation is attempted with missing required fields, the system should identify and request the missing information
- **Data Type Mismatches**: When incorrect data types are provided, the system should gracefully handle conversion or request correct format

### AI Service Errors
- **Gemini API Failures**: When the Gemini API is unavailable, the system should fall back to rule-based recommendations with appropriate user notification
- **Recommendation Generation Timeout**: When AI recommendation generation exceeds 30 seconds, the system should provide basic rule-based recommendations and retry AI generation in background
- **Invalid AI Responses**: When AI returns malformed or inappropriate recommendations, the system should validate and sanitize responses before presenting to users

### External Service Errors
- **Government Schemes API Failures**: When scheme data is unavailable, the system should use cached scheme information and notify users of potential outdated information
- **Market Data Service Errors**: When market data is unavailable, the system should use last known good data with appropriate timestamps and warnings
- **Scam Alert Service Failures**: When scam detection services are down, the system should use local scam database and provide general safety warnings

### Data Persistence Errors
- **Database Connection Failures**: When database is unavailable, the system should queue operations for retry and provide appropriate user feedback
- **Data Corruption**: When stored data is corrupted, the system should attempt recovery from backups and request user to re-enter critical information if necessary
- **Encryption/Decryption Errors**: When data encryption fails, the system should prevent data storage and request user to retry the operation

### Authentication and Security Errors
- **Session Expiry**: When user sessions expire, the system should gracefully redirect to login with preservation of user's current context where possible
- **Authentication Failures**: When login attempts fail, the system should implement progressive delays and account lockout after multiple failures
- **Data Access Violations**: When unauthorized access is attempted, the system should log the attempt and deny access with appropriate error messages

## Testing Strategy

### Dual Testing Approach

Arth Sakhi will implement a comprehensive testing strategy combining unit tests and property-based tests to ensure both specific functionality and universal correctness properties.

**Unit Testing Focus:**
- Specific examples of profile creation and validation
- Edge cases for financial calculations (zero income, maximum income)
- Integration points between AI engine and recommendation service
- Error conditions and exception handling
- Authentication flow and session management
- Multilingual content rendering for specific languages

**Property-Based Testing Focus:**
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Financial calculation correctness across all possible user profiles
- AI recommendation consistency and appropriateness
- Data encryption and security properties
- Performance characteristics under various load conditions

### Property-Based Testing Configuration

**Testing Framework**: We will use **fast-check** for JavaScript/TypeScript property-based testing, which provides excellent support for generating complex financial data structures and user profiles.

**Test Configuration:**
- **Minimum 100 iterations** per property test to ensure statistical confidence
- **Custom generators** for Indian financial context (valid PIN codes, realistic income ranges, Indian investment instruments)
- **Shrinking support** to find minimal failing examples when properties fail
- **Deterministic replay** using seeds for reproducible test failures

**Property Test Tagging:**
Each property-based test must include a comment tag referencing its design document property:
```typescript
// Feature: arth-sakhi, Property 1: Complete Profile Creation
// Feature: arth-sakhi, Property 5: Emergency Fund Calculation
```

**Test Data Generation:**
- **User Profiles**: Generate realistic combinations of age (20-28), income (₹15,000-₹50,000), expenses, locations (Indian cities), risk appetites, and goals
- **Financial Instruments**: Generate valid Indian investment options (RD, FD, SIP, mutual funds, stocks) with realistic parameters
- **Government Schemes**: Generate scheme data with various eligibility criteria matching target demographics
- **Multilingual Content**: Generate content in English, Hindi, and Marathi with proper Unicode handling

**Integration with CI/CD:**
- Property tests run on every commit and pull request
- Performance property tests run nightly with extended iteration counts
- Failed property tests automatically create issues with minimal failing examples
- Test coverage reports include both unit and property test coverage metrics

### Testing Priorities

1. **Critical Path Testing**: Profile creation → AI recommendation → roadmap generation
2. **Financial Safety Testing**: Investment limits, risk warnings, scam detection
3. **Security Testing**: Data encryption, session management, authentication
4. **Performance Testing**: Response times, concurrent user handling, offline functionality
5. **Localization Testing**: Multilingual support across all user journeys
6. **Integration Testing**: External API failures, fallback mechanisms, error recovery