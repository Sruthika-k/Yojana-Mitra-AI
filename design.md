# Design Document: Yojana Mitra

## Overview

Yojana Mitra is a serverless, voice-first AI assistant built on AWS that helps Indian citizens discover government schemes they're eligible for. The system uses a hybrid eligibility engine combining rule-based filtering with LLM-powered reasoning to provide accurate, personalized recommendations in multiple Indian languages.

The architecture leverages AWS managed services for scalability, reliability, and cost-effectiveness:
- **Amazon API Gateway** for RESTful API endpoints
- **AWS Lambda** for serverless compute
- **Amazon DynamoDB** for NoSQL data storage
- **Amazon Bedrock** for LLM capabilities
- **Amazon Transcribe** for speech-to-text
- **Amazon Polly** for text-to-speech
- **Amazon CloudWatch** for monitoring and logging

The system is designed to serve users with varying levels of digital literacy, particularly in rural areas, through simple voice interactions in their local language.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Client Layer                                │
│  (Voice Interface / Mobile App / WhatsApp / SMS)                    │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             │ HTTPS/TLS
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      AWS API Gateway                                 │
│  - REST API Endpoints                                               │
│  - Rate Limiting                                                    │
│  - Request Validation                                               │
│  - Authentication                                                   │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             │ Invokes
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Lambda Functions Layer                          │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   Voice      │  │  Eligibility │  │   Profile    │             │
│  │  Processing  │  │   Matching   │  │  Management  │             │
│  │   Lambda     │  │    Lambda    │  │    Lambda    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │   Scheme     │  │  Document    │                                │
│  │  Retrieval   │  │  Checklist   │                                │
│  │   Lambda     │  │    Lambda    │                                │
│  └──────────────┘  └──────────────┘                                │
└────────────────────────────────────────────────────────────────────┘
         │                    │                    │
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Amazon         │  │  Amazon         │  │  Amazon         │
│  Transcribe     │  │  Bedrock        │  │  Polly          │
│  (STT)          │  │  (LLM)          │  │  (TTS)          │
└─────────────────┘  └─────────────────┘  └─────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Amazon         │
                    │  DynamoDB       │
                    │  - Users Table  │
                    │  - Schemes Table│
                    └─────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Amazon         │
                    │  CloudWatch     │
                    │  (Logs/Metrics) │
                    └─────────────────┘
```

### Component-Level Architecture

#### 1. API Gateway Layer

**Purpose**: Entry point for all client requests, providing RESTful API endpoints.

**Key Endpoints**:
- `POST /voice/transcribe` - Convert voice input to text
- `POST /voice/synthesize` - Convert text to speech
- `POST /users/profile` - Create or update user profile
- `GET /users/{userId}/profile` - Retrieve user profile
- `POST /schemes/search` - Search schemes by criteria
- `POST /eligibility/match` - Get personalized scheme recommendations
- `GET /schemes/{schemeId}` - Get detailed scheme information
- `POST /schemes/{schemeId}/documents` - Generate document checklist

**Configuration**:
- Request/response validation using JSON schemas
- Rate limiting: 100 requests per minute per user
- CORS enabled for web clients
- API key authentication for external integrations
- Request timeout: 29 seconds (Lambda max - 1 second buffer)

#### 2. Lambda Functions

**Voice Processing Lambda**
- **Trigger**: API Gateway `/voice/transcribe` and `/voice/synthesize`
- **Responsibilities**:
  - Invoke Amazon Transcribe for speech-to-text conversion
  - Invoke Amazon Polly for text-to-speech conversion
  - Handle language selection (Hindi, Tamil, Telugu, Bengali, etc.)
  - Manage low-confidence transcription retries
- **Memory**: 512 MB
- **Timeout**: 30 seconds
- **IAM Permissions**: transcribe:*, polly:SynthesizeSpeech

**Eligibility Matching Lambda**
- **Trigger**: API Gateway `/eligibility/match`
- **Responsibilities**:
  - Execute hybrid eligibility engine
  - Apply rule-based filtering on user profile
  - Invoke Bedrock for LLM-based reasoning on borderline cases
  - Calculate eligibility scores (0-100)
  - Rank and return matching schemes
- **Memory**: 1024 MB
- **Timeout**: 30 seconds
- **IAM Permissions**: dynamodb:Query, dynamodb:Scan, bedrock:InvokeModel

**Profile Management Lambda**
- **Trigger**: API Gateway `/users/profile` endpoints
- **Responsibilities**:
  - Create new user profiles
  - Update existing user profiles
  - Retrieve user profiles by userId
  - Validate required profile fields
  - Persist language preferences
- **Memory**: 256 MB
- **Timeout**: 10 seconds
- **IAM Permissions**: dynamodb:PutItem, dynamodb:GetItem, dynamodb:UpdateItem

**Scheme Retrieval Lambda**
- **Trigger**: API Gateway `/schemes/*` endpoints
- **Responsibilities**:
  - Query schemes by category, department, or criteria
  - Retrieve detailed scheme information
  - Return scheme data with eligibility rules
- **Memory**: 512 MB
- **Timeout**: 10 seconds
- **IAM Permissions**: dynamodb:Query, dynamodb:GetItem

**Document Checklist Lambda**
- **Trigger**: API Gateway `/schemes/{schemeId}/documents`
- **Responsibilities**:
  - Generate personalized document checklists
  - Filter documents based on user profile
  - Translate document names to user's language using Bedrock
  - Provide document descriptions
- **Memory**: 512 MB
- **Timeout**: 15 seconds
- **IAM Permissions**: dynamodb:GetItem, bedrock:InvokeModel

#### 3. AWS Managed Services Integration

**Amazon Transcribe**
- **Purpose**: Convert voice input to text
- **Configuration**:
  - Streaming transcription for real-time processing
  - Language identification enabled
  - Supported languages: hi-IN (Hindi), ta-IN (Tamil), te-IN (Telugu), bn-IN (Bengali)
  - Custom vocabulary for government scheme terminology
  - Confidence score threshold: 0.7 (request retry if below)

**Amazon Polly**
- **Purpose**: Convert text responses to speech
- **Configuration**:
  - Neural voices for natural-sounding speech
  - Supported voices: Aditi (Hindi), Kajal (Hindi), regional voices as available
  - Speech rate: 90% of normal (slower for better comprehension)
  - Output format: MP3 for broad compatibility
  - SSML support for pronunciation control

**Amazon Bedrock**
- **Purpose**: LLM-based reasoning and text generation
- **Model**: Claude 3 Sonnet (anthropic.claude-3-sonnet-20240229-v1:0)
- **Use Cases**:
  - Nuanced eligibility reasoning for borderline cases
  - Simplifying complex government terminology
  - Generating explanations in user's language
  - Translating document names and descriptions
- **Configuration**:
  - Temperature: 0.3 (more deterministic for factual accuracy)
  - Max tokens: 2048
  - Streaming enabled for faster perceived response
  - System prompt includes context about Indian government schemes

**Amazon DynamoDB**
- **Purpose**: NoSQL database for user profiles and scheme data
- **Tables**: See DynamoDB Schema Design section below
- **Configuration**:
  - On-demand billing mode for variable workload
  - Point-in-time recovery enabled
  - Encryption at rest using AWS managed keys
  - Global secondary indexes for efficient querying

**Amazon CloudWatch**
- **Purpose**: Monitoring, logging, and alerting
- **Configuration**:
  - Lambda function logs with 7-day retention
  - Custom metrics for eligibility matching performance
  - Alarms for error rates > 5%
  - Alarms for API Gateway 4xx/5xx errors
  - Dashboard for real-time system health

## Data Models

### DynamoDB Schema Design

#### Users Table

**Purpose**: Store user profiles and preferences

**Primary Key**:
- Partition Key: `userId` (String) - UUID v4

**Attributes**:
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "phoneNumber": "+919876543210",
  "demographics": {
    "age": 35,
    "gender": "female",
    "state": "Tamil Nadu",
    "district": "Chennai",
    "pincode": "600001",
    "income": 180000,
    "occupation": "farmer",
    "casteCategory": "OBC",
    "educationLevel": "10th"
  },
  "preferences": {
    "language": "ta-IN",
    "literacyLevel": "basic"
  },
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-20T14:45:00Z"
}
```

**Indexes**:
- GSI: `phoneNumber-index` (for user lookup by phone)
  - Partition Key: `phoneNumber`

#### Schemes Table

**Purpose**: Store government scheme information and eligibility criteria

**Primary Key**:
- Partition Key: `schemeId` (String) - UUID v4

**Attributes**:
```json
{
  "schemeId": "scheme-123e4567-e89b-12d3-a456-426614174000",
  "name": {
    "en": "Pradhan Mantri Kisan Samman Nidhi",
    "hi": "प्रधानमंत्री किसान सम्मान निधि",
    "ta": "பிரதம மந்திரி கிசான் சம்மான் நிதி"
  },
  "category": "agriculture",
  "department": "Ministry of Agriculture",
  "description": {
    "en": "Income support to farmer families...",
    "hi": "किसान परिवारों को आय सहायता...",
    "ta": "விவசாயி குடும்பங்களுக்கு வருமான ஆதரவு..."
  },
  "eligibilityRules": {
    "mandatory": {
      "occupation": ["farmer", "agricultural_worker"],
      "landOwnership": "<=2_hectares"
    },
    "optional": {
      "income": "<=200000",
      "casteCategory": ["SC", "ST", "OBC"]
    }
  },
  "benefits": {
    "en": "₹6000 per year in three installments",
    "hi": "तीन किस्तों में प्रति वर्ष ₹6000",
    "ta": "மூன்று தவணைகளில் ஆண்டுக்கு ₹6000"
  },
  "requiredDocuments": [
    {
      "id": "aadhaar",
      "name": {
        "en": "Aadhaar Card",
        "hi": "आधार कार्ड",
        "ta": "ஆதார் அட்டை"
      },
      "description": {
        "en": "Government-issued identity proof",
        "hi": "सरकार द्वारा जारी पहचान प्रमाण",
        "ta": "அரசு வழங்கிய அடையாள சான்று"
      },
      "applicableIf": "always"
    },
    {
      "id": "land_records",
      "name": {
        "en": "Land Ownership Records",
        "hi": "भूमि स्वामित्व रिकॉर्ड",
        "ta": "நில உரிமை பதிவுகள்"
      },
      "applicableIf": "occupation=farmer"
    }
  ],
  "applicationProcess": {
    "en": "Apply online at pmkisan.gov.in or visit nearest CSC",
    "hi": "pmkisan.gov.in पर ऑनलाइन आवेदन करें या निकटतम CSC पर जाएं",
    "ta": "pmkisan.gov.in இல் ஆன்லைனில் விண்ணப்பிக்கவும் அல்லது அருகிலுள்ள CSC ஐப் பார்வையிடவும்"
  },
  "state": "all",
  "isActive": true,
  "createdAt": "2024-01-01T00:00:00Z",
  "updatedAt": "2024-01-15T10:00:00Z"
}
```

**Indexes**:
- GSI: `category-index`
  - Partition Key: `category`
  - Sort Key: `updatedAt`
- GSI: `state-category-index`
  - Partition Key: `state`
  - Sort Key: `category`

### Data Flow

#### Voice Input to Scheme Recommendation Flow

```
1. User speaks query in local language
   ↓
2. Client sends audio to API Gateway → /voice/transcribe
   ↓
3. Voice Processing Lambda invokes Amazon Transcribe
   ↓
4. Transcribe returns text + confidence score
   ↓
5. If confidence < 0.7: Request user to repeat
   If confidence >= 0.7: Continue
   ↓
6. Extract intent from transcribed text
   ↓
7. If intent = "find schemes":
   - Retrieve user profile from DynamoDB (Profile Management Lambda)
   - Call Eligibility Matching Lambda with userId
   ↓
8. Eligibility Matching Lambda:
   a. Query all active schemes from DynamoDB
   b. Apply rule-based filtering (mandatory criteria)
   c. For borderline cases, invoke Bedrock for nuanced reasoning
   d. Calculate eligibility scores (0-100)
   e. Rank schemes by score
   f. Return top N schemes
   ↓
9. For each scheme, invoke Bedrock to simplify description
   ↓
10. Format response in user's language
    ↓
11. Voice Processing Lambda invokes Polly for TTS
    ↓
12. Return audio response to client
```

#### Profile Creation Flow

```
1. User provides demographic information via voice
   ↓
2. Voice Processing Lambda transcribes input
   ↓
3. Extract structured data from transcription
   ↓
4. Call Profile Management Lambda → POST /users/profile
   ↓
5. Validate required fields:
   - age, gender, location, income, occupation
   ↓
6. If validation fails: Return specific error message
   If validation passes: Continue
   ↓
7. Generate userId (UUID v4)
   ↓
8. Store profile in DynamoDB Users table
   ↓
9. Return userId and confirmation message
   ↓
10. Convert confirmation to speech via Polly
    ↓
11. Return audio response to client
```

## Components and Interfaces

### Hybrid Eligibility Engine

The eligibility engine uses a two-phase approach:

**Phase 1: Rule-Based Filtering**

**Purpose**: Quickly eliminate schemes where user clearly doesn't meet mandatory criteria.

**Algorithm**:
```python
def rule_based_filter(user_profile, schemes):
    eligible_schemes = []
    
    for scheme in schemes:
        mandatory_criteria = scheme.eligibilityRules.mandatory
        meets_all_mandatory = True
        
        for criterion, required_value in mandatory_criteria.items():
            user_value = user_profile.demographics.get(criterion)
            
            if not matches_criterion(user_value, required_value):
                meets_all_mandatory = False
                break
        
        if meets_all_mandatory:
            eligible_schemes.append(scheme)
    
    return eligible_schemes

def matches_criterion(user_value, required_value):
    # Handle different criterion types
    if isinstance(required_value, list):
        return user_value in required_value
    elif isinstance(required_value, str) and required_value.startswith('<='):
        threshold = int(required_value[2:])
        return user_value <= threshold
    elif isinstance(required_value, str) and required_value.startswith('>='):
        threshold = int(required_value[2:])
        return user_value >= threshold
    else:
        return user_value == required_value
```

**Phase 2: LLM-Based Reasoning**

**Purpose**: Handle nuanced cases where eligibility isn't clear-cut.

**When to Use**:
- User meets mandatory criteria but eligibility rules have complex conditions
- Scheme has contextual requirements (e.g., "primary breadwinner", "marginalized community")
- User profile has missing optional fields that might affect eligibility

**Algorithm**:
```python
def llm_based_reasoning(user_profile, scheme, bedrock_client):
    prompt = f"""
You are an expert on Indian government schemes. Analyze if this user is eligible for the scheme.

User Profile:
{json.dumps(user_profile, indent=2)}

Scheme: {scheme.name['en']}
Eligibility Rules: {json.dumps(scheme.eligibilityRules, indent=2)}

Provide:
1. Eligibility assessment (Yes/No/Partial)
2. Confidence score (0-100)
3. Brief reasoning
4. Missing information (if any)

Format your response as JSON.
"""

    response = bedrock_client.invoke_model(
        modelId='anthropic.claude-3-sonnet-20240229-v1:0',
        body=json.dumps({
            'anthropic_version': 'bedrock-2023-05-31',
            'max_tokens': 1024,
            'temperature': 0.3,
            'messages': [{'role': 'user', 'content': prompt}]
        })
    )
    
    return parse_llm_response(response)
```

**Phase 3: Score Calculation**

**Purpose**: Assign numerical scores (0-100) to rank schemes.

**Algorithm**:
```python
def calculate_eligibility_score(user_profile, scheme, llm_assessment=None):
    score = 0
    
    # Base score for meeting mandatory criteria (already filtered)
    score += 50
    
    # Add points for optional criteria
    optional_criteria = scheme.eligibilityRules.optional
    optional_matches = 0
    
    for criterion, required_value in optional_criteria.items():
        user_value = user_profile.demographics.get(criterion)
        if matches_criterion(user_value, required_value):
            optional_matches += 1
    
    # Each optional match adds points
    if len(optional_criteria) > 0:
        optional_score = (optional_matches / len(optional_criteria)) * 30
        score += optional_score
    
    # Add LLM confidence if available
    if llm_assessment:
        llm_confidence = llm_assessment.confidence_score / 100 * 20
        score += llm_confidence
    
    # Cap at 100
    return min(score, 100)
```

### Multilingual Pipeline

**Purpose**: Support multiple Indian languages throughout the user journey.

**Components**:

1. **Language Detection**
   - Use Amazon Transcribe's automatic language identification
   - Fallback to user's saved language preference
   - Supported languages: Hindi (hi-IN), Tamil (ta-IN), Telugu (te-IN), Bengali (bn-IN)

2. **Content Translation**
   - Store scheme data in multiple languages in DynamoDB
   - Use Bedrock for on-the-fly translation of dynamic content
   - Translation prompt template:
   ```python
   def translate_content(text, target_language, bedrock_client):
       language_names = {
           'hi-IN': 'Hindi',
           'ta-IN': 'Tamil',
           'te-IN': 'Telugu',
           'bn-IN': 'Bengali'
       }
       
       prompt = f"""
Translate the following text to {language_names[target_language]}. 
Keep government scheme names and technical terms in their original form.
Use simple, clear language suitable for users with basic literacy.

Text: {text}

Translation:
"""
       
       response = bedrock_client.invoke_model(
           modelId='anthropic.claude-3-sonnet-20240229-v1:0',
           body=json.dumps({
               'anthropic_version': 'bedrock-2023-05-31',
               'max_tokens': 2048,
               'temperature': 0.3,
               'messages': [{'role': 'user', 'content': prompt}]
           })
       )
       
       return extract_translation(response)
   ```

3. **Text Simplification**
   - Use Bedrock to simplify complex government terminology
   - Adapt language complexity based on user's literacy level
   - Simplification prompt template:
   ```python
   def simplify_text(text, literacy_level, language, bedrock_client):
       literacy_instructions = {
           'basic': 'Use very simple words. Avoid technical terms. Use short sentences.',
           'intermediate': 'Use common words. Explain technical terms briefly.',
           'advanced': 'Use standard language. Technical terms are acceptable.'
       }
       
       prompt = f"""
Simplify the following government scheme information.
Language: {language}
Literacy Level: {literacy_level}
Instructions: {literacy_instructions[literacy_level]}

Original Text: {text}

Simplified Text:
"""
       
       response = bedrock_client.invoke_model(
           modelId='anthropic.claude-3-sonnet-20240229-v1:0',
           body=json.dumps({
               'anthropic_version': 'bedrock-2023-05-31',
               'max_tokens': 2048,
               'temperature': 0.3,
               'messages': [{'role': 'user', 'content': prompt}]
           })
       )
       
       return extract_simplified_text(response)
   ```

4. **Voice Synthesis**
   - Use Amazon Polly with appropriate voice for each language
   - Voice mapping:
     - Hindi: Aditi (female, neural) or Kajal (female, neural)
     - Tamil: Regional voice if available, else use transliteration
     - Telugu: Regional voice if available
     - Bengali: Regional voice if available
   - Speech rate: 90% (slower for better comprehension)
   - Use SSML for proper pronunciation of scheme names and numbers

### Document Checklist Generation

**Purpose**: Create personalized document lists based on user profile and scheme requirements.

**Algorithm**:
```python
def generate_document_checklist(user_profile, scheme, language):
    checklist = []
    
    for document in scheme.requiredDocuments:
        # Check if document is applicable
        if document.applicableIf == "always":
            include = True
        else:
            # Parse condition (e.g., "occupation=farmer")
            include = evaluate_condition(document.applicableIf, user_profile)
        
        if include:
            checklist.append({
                'name': document.name[language],
                'description': document.description[language],
                'id': document.id
            })
    
    return checklist

def evaluate_condition(condition, user_profile):
    # Parse condition string (e.g., "occupation=farmer")
    if '=' in condition:
        field, value = condition.split('=')
        user_value = user_profile.demographics.get(field)
        return user_value == value
    elif '!=' in condition:
        field, value = condition.split('!=')
        user_value = user_profile.demographics.get(field)
        return user_value != value
    else:
        return True
```

### Error Handling Strategy

**Retry Logic with Exponential Backoff**:
```python
import time
import random

def invoke_with_retry(service_call, max_retries=3, base_delay=1):
    for attempt in range(max_retries):
        try:
            return service_call()
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            
            # Exponential backoff with jitter
            delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
            time.sleep(delay)
            
            # Log retry attempt
            print(f"Retry attempt {attempt + 1} after {delay}s")
```

**Error Response Format**:
```json
{
  "error": {
    "code": "TRANSCRIPTION_FAILED",
    "message": {
      "en": "We couldn't understand your voice. Please try again.",
      "hi": "हम आपकी आवाज़ नहीं समझ सके। कृपया पुनः प्रयास करें।",
      "ta": "உங்கள் குரலை எங்களால் புரிந்து கொள்ள முடியவில்லை. மீண்டும் முயற்சிக்கவும்."
    },
    "retryable": true,
    "suggestedAction": "RETRY_VOICE_INPUT"
  }
}
```

**Error Categories**:
- `TRANSCRIPTION_FAILED`: Low confidence transcription
- `PROFILE_INCOMPLETE`: Missing required profile fields
- `SERVICE_UNAVAILABLE`: AWS service temporarily unavailable
- `VALIDATION_ERROR`: Invalid input data
- `NOT_FOUND`: Resource not found (user/scheme)
- `RATE_LIMIT_EXCEEDED`: Too many requests

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, let me analyze the acceptance criteria for testability:


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Consolidation Opportunities**:
1. Properties 3.2, 3.3, 3.4 (profile storage, retrieval, update) can be combined into a comprehensive profile persistence property
2. Properties 2.2, 2.4, 8.3 (language consistency) can be combined into a single language preference property
3. Properties 6.2 and 6.3 (mandatory vs optional criteria scoring) can be combined into a comprehensive scoring property
4. Properties 12.4 and 10.5 (error logging) are redundant - one comprehensive logging property suffices
5. Properties 1.1 and 2.3 (AWS service integration) are integration tests, not core business logic properties
6. Properties 9.3 and 9.5 (API routing and error responses) can be combined into API behavior property

**Properties to Keep**:
- Core eligibility engine properties (rule-based filtering, scoring, ranking)
- Data validation and error handling properties
- Language and multilingual support properties
- Document checklist generation properties
- Performance properties (where measurable)
- Security properties (authentication, data retention)

### Correctness Properties

Property 1: Profile Persistence Round-Trip
*For any* valid user profile, storing it in DynamoDB and then retrieving it by userId should return an equivalent profile with all demographic and preference data intact.
**Validates: Requirements 3.2, 3.3, 3.4**

Property 2: Profile Update Consistency
*For any* existing user profile and valid update data, after updating the profile, subsequent retrievals should reflect the updated values.
**Validates: Requirements 3.4**

Property 3: Language Preference Consistency
*For any* user with a selected language preference, all system outputs (scheme information, error messages, document names) should be in that language.
**Validates: Requirements 2.2, 2.4, 8.3**

Property 4: Low Confidence Transcription Retry
*For any* voice transcription with confidence score below 0.7, the system should return a retry request rather than proceeding with intent extraction.
**Validates: Requirements 1.3**

Property 5: Required Profile Fields Validation
*For any* eligibility matching request, if the user profile is missing required fields (age, gender, location, income, occupation), the system should return a validation error with specific guidance on missing fields.
**Validates: Requirements 3.5, 12.5**

Property 6: Scheme Data Completeness
*For any* scheme stored in DynamoDB, it must include all mandatory fields: name, description, eligibility rules, required documents, benefits, and application process.
**Validates: Requirements 4.1, 4.2**

Property 7: Scheme Query Filtering
*For any* query by category or department, all returned schemes should match the specified filter criteria, and no matching schemes should be omitted.
**Validates: Requirements 4.3**

Property 8: Rule-Based Filtering Correctness
*For any* user profile and scheme with mandatory eligibility criteria, the scheme should pass rule-based filtering if and only if the user meets all mandatory criteria.
**Validates: Requirements 5.1**

Property 9: Eligibility Score Bounds
*For any* calculated eligibility score, the value must be between 0 and 100 inclusive.
**Validates: Requirements 6.5**

Property 10: Eligibility Score Ordering
*For any* user profile, schemes where the user meets all mandatory criteria should receive higher scores than schemes where the user meets only some criteria.
**Validates: Requirements 6.2, 6.3**

Property 11: Scheme Ranking by Score
*For any* list of eligible schemes with scores, the returned list should be sorted in descending order by eligibility score.
**Validates: Requirements 5.4**

Property 12: Score Includes All Criteria
*For any* user profile and scheme, the eligibility score calculation should consider all matching criteria from the user profile (both mandatory and optional).
**Validates: Requirements 6.1**

Property 13: Document Checklist Personalization
*For any* scheme and user profile, the generated document checklist should include only documents where the applicability condition evaluates to true for that user's profile.
**Validates: Requirements 8.1, 8.2**

Property 14: Document Checklist Completeness
*For any* document in a generated checklist, it must include both a name and a description in the user's selected language.
**Validates: Requirements 8.3, 8.4**

Property 15: API Rate Limiting
*For any* user making more than 100 requests per minute, subsequent requests should be rejected with HTTP 429 (Too Many Requests) status code.
**Validates: Requirements 9.4**

Property 16: API Error Response Format
*For any* API error condition, the response should include an appropriate HTTP status code (4xx for client errors, 5xx for server errors) and a structured error message in the user's language.
**Validates: Requirements 9.5, 12.1**

Property 17: Exponential Backoff Retry Pattern
*For any* external service failure (Transcribe, Polly, Bedrock), retry delays should follow exponential backoff pattern: delay(n) = base_delay * 2^n + jitter, where n is the retry attempt number.
**Validates: Requirements 12.2**

Property 18: Error Logging Completeness
*For any* error that occurs in the system, a log entry should be created in CloudWatch containing the error type, message, timestamp, and relevant context.
**Validates: Requirements 12.4**

Property 19: Unauthenticated Request Rejection
*For any* API request without valid authentication credentials, the system should return HTTP 401 (Unauthorized) status code.
**Validates: Requirements 13.3**

Property 20: Voice Recording Non-Persistence
*For any* voice input processed by the system, after transcription is complete, no audio file should remain in any storage system (S3, EFS, or temporary storage).
**Validates: Requirements 13.4**

Property 21: Transcription Performance Bound
*For any* audio input of 30 seconds or less, the transcription process should complete within 5 seconds.
**Validates: Requirements 14.1**

Property 22: Eligibility Matching Performance Bound
*For any* user profile and scheme database containing up to 1000 schemes, the eligibility matching process should return results within 3 seconds.
**Validates: Requirements 14.2**

Property 23: LLM Response Streaming
*For any* LLM-generated response, the system should stream the response incrementally rather than waiting for the complete response before returning data to the client.
**Validates: Requirements 14.4**

Property 24: Intent Extraction After Successful Transcription
*For any* successfully transcribed voice input (confidence >= 0.7), the system should invoke intent extraction processing.
**Validates: Requirements 1.4**

Property 25: Clarification Request Handling
*For any* user clarification request, the system should invoke Amazon Bedrock to generate an explanation adapted to the user's language and literacy level.
**Validates: Requirements 7.2, 7.3**

## Error Handling

### Error Categories and Responses

**1. Transcription Errors**
- **Low Confidence**: Confidence score < 0.7
  - Action: Request user to repeat input
  - Response: User-friendly message in selected language
  - Retryable: Yes
  
- **Language Not Supported**: Audio in unsupported language
  - Action: Inform user of supported languages
  - Response: List of supported languages
  - Retryable: Yes

- **Audio Quality Issues**: Excessive noise or distortion
  - Action: Request clearer audio input
  - Response: Guidance on improving audio quality
  - Retryable: Yes

**2. Profile Validation Errors**
- **Missing Required Fields**: Age, gender, location, income, or occupation missing
  - Action: Return specific list of missing fields
  - Response: Field-by-field guidance
  - Retryable: Yes (after user provides data)

- **Invalid Field Values**: Out-of-range or malformed data
  - Action: Return validation error with constraints
  - Response: Expected format and valid ranges
  - Retryable: Yes

**3. Service Availability Errors**
- **AWS Service Unavailable**: Transcribe, Polly, Bedrock, or DynamoDB unavailable
  - Action: Retry with exponential backoff (max 3 attempts)
  - Response: "Service temporarily unavailable, please try again"
  - Retryable: Yes
  - Logging: Log service name, error details, retry attempts

- **Timeout**: Lambda function or service call exceeds timeout
  - Action: Return timeout error
  - Response: "Request took too long, please try again"
  - Retryable: Yes

**4. Data Not Found Errors**
- **User Not Found**: userId doesn't exist in database
  - Action: Return 404 error
  - Response: "User profile not found"
  - Retryable: No

- **Scheme Not Found**: schemeId doesn't exist
  - Action: Return 404 error
  - Response: "Scheme not found"
  - Retryable: No

**5. Rate Limiting Errors**
- **Rate Limit Exceeded**: More than 100 requests per minute
  - Action: Return 429 error
  - Response: "Too many requests, please wait"
  - Retryable: Yes (after waiting)

### Retry Strategy

```python
class RetryConfig:
    MAX_RETRIES = 3
    BASE_DELAY = 1  # seconds
    MAX_DELAY = 10  # seconds
    
    RETRYABLE_ERRORS = [
        'ServiceUnavailable',
        'ThrottlingException',
        'RequestTimeout',
        'InternalServerError'
    ]

def should_retry(error, attempt):
    if attempt >= RetryConfig.MAX_RETRIES:
        return False
    
    return error.code in RetryConfig.RETRYABLE_ERRORS

def calculate_delay(attempt):
    delay = RetryConfig.BASE_DELAY * (2 ** attempt)
    jitter = random.uniform(0, 1)
    return min(delay + jitter, RetryConfig.MAX_DELAY)
```

## Testing Strategy

### Dual Testing Approach

The system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific voice input examples (clear audio, noisy audio, different languages)
- Specific user profiles (complete, incomplete, edge cases)
- Specific schemes (simple eligibility, complex eligibility)
- Error conditions (service failures, invalid inputs)
- Integration between components (Lambda → DynamoDB, Lambda → Bedrock)

**Property-Based Tests**: Verify universal properties across all inputs
- Profile persistence and retrieval across random profiles
- Eligibility scoring across random user profiles and schemes
- Language consistency across random content and languages
- Document checklist generation across random schemes and profiles
- API error handling across random error conditions

### Property-Based Testing Configuration

**Framework**: Use appropriate PBT library for implementation language
- Python: Hypothesis
- TypeScript/JavaScript: fast-check
- Java: jqwik

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: yojana-mitra, Property {number}: {property_text}**
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing examples

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st
import pytest

@given(
    user_profile=st.builds(UserProfile,
        age=st.integers(min_value=18, max_value=100),
        gender=st.sampled_from(['male', 'female', 'other']),
        income=st.integers(min_value=0, max_value=10000000),
        occupation=st.sampled_from(['farmer', 'worker', 'student', 'unemployed']),
        # ... other fields
    )
)
@pytest.mark.property_test
@pytest.mark.tag("Feature: yojana-mitra, Property 1: Profile Persistence Round-Trip")
def test_profile_persistence_round_trip(user_profile, dynamodb_client):
    """
    Property 1: For any valid user profile, storing and retrieving 
    should return equivalent data.
    """
    # Store profile
    user_id = store_profile(dynamodb_client, user_profile)
    
    # Retrieve profile
    retrieved_profile = get_profile(dynamodb_client, user_id)
    
    # Assert equivalence
    assert retrieved_profile == user_profile
```

### Test Coverage Goals

- **Unit Test Coverage**: 80% code coverage minimum
- **Property Test Coverage**: All 25 correctness properties implemented
- **Integration Test Coverage**: All API endpoints and Lambda functions
- **Performance Test Coverage**: Properties 21, 22, 23 (latency bounds)

### Testing Environments

**Local Development**:
- LocalStack for AWS service mocking
- DynamoDB Local for database testing
- Mock Bedrock responses for LLM testing

**CI/CD Pipeline**:
- Automated unit and property tests on every commit
- Integration tests on staging environment
- Performance tests on production-like environment

**Production Monitoring**:
- CloudWatch alarms for error rates
- X-Ray tracing for performance monitoring
- Real user monitoring for voice quality

## Scalability Considerations

### Horizontal Scaling

**Lambda Auto-Scaling**:
- Concurrent execution limit: 1000 (adjustable)
- Reserved concurrency for critical functions (eligibility matching)
- Provisioned concurrency for predictable workloads

**DynamoDB Scaling**:
- On-demand billing mode for automatic scaling
- Adaptive capacity for handling traffic spikes
- Global tables for multi-region deployment (future)

### Performance Optimization

**Caching Strategy**:
```python
# Cache frequently accessed schemes
from functools import lru_cache

@lru_cache(maxsize=1000)
def get_scheme_by_id(scheme_id):
    return dynamodb.get_item(
        TableName='Schemes',
        Key={'schemeId': scheme_id}
    )

# Cache user profiles for session duration
session_cache = {}

def get_user_profile_cached(user_id, session_id):
    cache_key = f"{user_id}:{session_id}"
    if cache_key not in session_cache:
        session_cache[cache_key] = get_user_profile(user_id)
    return session_cache[cache_key]
```

**Database Query Optimization**:
- Use GSI for efficient querying by category and state
- Batch operations for retrieving multiple schemes
- Projection expressions to retrieve only needed attributes
- Consistent reads only when necessary (use eventual consistency for reads)

**LLM Response Optimization**:
- Stream responses to reduce perceived latency
- Cache common simplifications and translations
- Use smaller, faster models for simple tasks
- Batch multiple LLM calls when possible

### Load Distribution

**Geographic Distribution**:
- Deploy Lambda functions in multiple AWS regions
- Use Route 53 for geographic routing
- CloudFront for API Gateway caching (static content)

**Traffic Management**:
- API Gateway throttling per user/API key
- Lambda reserved concurrency for critical functions
- SQS for asynchronous processing of non-urgent tasks

## Security & Data Privacy

### Data Protection

**Encryption**:
- **At Rest**: DynamoDB encryption using AWS managed keys (AES-256)
- **In Transit**: TLS 1.2+ for all API communications
- **Voice Data**: Not stored; processed in memory only

**Access Control**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/Users",
      "Condition": {
        "StringEquals": {
          "dynamodb:LeadingKeys": ["${aws:userid}"]
        }
      }
    }
  ]
}
```

**Authentication & Authorization**:
- API Gateway with API keys for external integrations
- Cognito user pools for user authentication (future)
- IAM roles with least-privilege principle
- Request signing for service-to-service communication

### Privacy Compliance

**Data Minimization**:
- Collect only necessary demographic information
- No storage of voice recordings
- Anonymize logs (remove PII)

**User Rights**:
- Profile deletion endpoint (GDPR right to be forgotten)
- Data export endpoint (GDPR right to data portability)
- Consent management for data collection

**Audit Logging**:
- CloudTrail for API access logs
- DynamoDB streams for data change tracking
- CloudWatch Logs for application logs (PII filtered)

### Security Best Practices

**Input Validation**:
```python
def validate_user_profile(profile):
    validators = {
        'age': lambda x: 18 <= x <= 100,
        'income': lambda x: 0 <= x <= 100000000,
        'phoneNumber': lambda x: re.match(r'^\+91\d{10}$', x),
        'pincode': lambda x: re.match(r'^\d{6}$', x)
    }
    
    for field, validator in validators.items():
        if field in profile and not validator(profile[field]):
            raise ValidationError(f"Invalid {field}")
```

**SQL Injection Prevention**: N/A (using DynamoDB, not SQL)

**XSS Prevention**: Sanitize all user inputs before displaying

**CSRF Protection**: Use CSRF tokens for state-changing operations

## Future Enhancements

### Phase 2 Features

**1. WhatsApp Integration**
- WhatsApp Business API integration
- Text-based conversational interface
- Support for voice messages via WhatsApp
- Status updates for application tracking

**2. SMS Support**
- Amazon SNS for SMS delivery
- USSD integration for feature phones
- SMS-based scheme search with keywords
- Application status via SMS

**3. Application Tracking**
- Track application status across schemes
- Notifications for status changes
- Document upload via mobile app
- Integration with government portals (DigiLocker)

**4. Advanced Personalization**
- Machine learning for better eligibility prediction
- Recommendation engine based on user behavior
- Proactive notifications for new relevant schemes
- Success rate prediction for applications

### Phase 3 Features

**1. Multi-State Support**
- State-specific scheme databases
- Regional language expansion (Marathi, Gujarati, Kannada, Malayalam, Punjabi)
- State government portal integrations
- Local CSC (Common Service Center) integration

**2. Offline Support**
- Progressive Web App (PWA) for offline access
- Cached scheme data for offline browsing
- Offline profile creation with sync
- SMS fallback for connectivity issues

**3. Community Features**
- User forums for scheme discussions
- Success stories and testimonials
- Peer-to-peer help for application process
- Local language content moderation

**4. Analytics & Insights**
- Dashboard for scheme administrators
- Usage analytics and user demographics
- Scheme popularity and success rates
- Gap analysis for underserved populations

### Technical Debt & Improvements

**1. Performance**
- Implement ElastiCache for frequently accessed data
- Use Lambda@Edge for global distribution
- Optimize Bedrock prompts for faster responses
- Implement request batching for DynamoDB

**2. Observability**
- Distributed tracing with X-Ray
- Custom CloudWatch metrics for business KPIs
- Real-time dashboards for system health
- Automated anomaly detection

**3. Testing**
- Chaos engineering for resilience testing
- Load testing for peak traffic scenarios
- Security penetration testing
- Accessibility testing for voice interfaces

**4. DevOps**
- Infrastructure as Code (Terraform/CDK)
- Automated deployment pipelines
- Blue-green deployments for zero downtime
- Automated rollback on errors

## Deployment Architecture

### Infrastructure as Code

**AWS CDK Stack Structure**:
```
yojana-mitra/
├── lib/
│   ├── api-gateway-stack.ts
│   ├── lambda-stack.ts
│   ├── dynamodb-stack.ts
│   ├── monitoring-stack.ts
│   └── security-stack.ts
├── lambda/
│   ├── voice-processing/
│   ├── eligibility-matching/
│   ├── profile-management/
│   ├── scheme-retrieval/
│   └── document-checklist/
└── test/
    ├── unit/
    ├── integration/
    └── property/
```

### CI/CD Pipeline

```
1. Code Commit → GitHub
   ↓
2. Automated Tests (Unit + Property)
   ↓
3. Build Lambda Packages
   ↓
4. Deploy to Dev Environment
   ↓
5. Integration Tests
   ↓
6. Deploy to Staging
   ↓
7. Performance Tests
   ↓
8. Manual Approval
   ↓
9. Deploy to Production (Blue-Green)
   ↓
10. Smoke Tests
    ↓
11. Monitor & Rollback if needed
```

### Monitoring & Alerting

**CloudWatch Alarms**:
- Lambda error rate > 5%
- API Gateway 5xx errors > 1%
- DynamoDB throttling events
- Transcribe/Polly/Bedrock failures
- Average response time > 3 seconds

**Dashboards**:
- Real-time request volume
- Error rates by endpoint
- Latency percentiles (p50, p95, p99)
- Cost tracking by service
- User engagement metrics

---

## Conclusion

This design document provides a comprehensive architecture for Yojana Mitra, a voice-first AI assistant for discovering government schemes. The system leverages AWS managed services for scalability and reliability, implements a hybrid eligibility engine for accurate recommendations, and supports multiple Indian languages for accessibility.

The design prioritizes:
- **User Experience**: Simple voice interactions for users with limited digital literacy
- **Accuracy**: Hybrid approach combining rule-based filtering with LLM reasoning
- **Scalability**: Serverless architecture that scales automatically
- **Security**: Encryption, authentication, and privacy-first design
- **Testability**: Comprehensive property-based testing for correctness guarantees

The implementation will follow the correctness properties defined in this document, ensuring that the system behaves correctly across all valid inputs and edge cases.
