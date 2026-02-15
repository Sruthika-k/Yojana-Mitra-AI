# Requirements Document: Yojana Mitra

## Introduction

Yojana Mitra is a voice-first AI assistant designed to help Indian citizens, particularly those in rural areas with limited digital literacy, discover and understand government schemes they are eligible for. The system uses a hybrid approach combining rule-based eligibility filtering with LLM-based reasoning to provide personalized scheme recommendations in the user's local language.

## Glossary

- **Yojana_Mitra**: The AI-powered voice assistant system
- **User**: An Indian citizen seeking information about government schemes
- **Scheme**: A government welfare program with specific eligibility criteria
- **Eligibility_Engine**: The hybrid system combining rule-based filtering and LLM reasoning
- **Voice_Input_Module**: The speech-to-text component using Amazon Transcribe
- **Voice_Output_Module**: The text-to-speech component using Amazon Polly
- **LLM_Service**: The language model service using Amazon Bedrock
- **User_Profile**: Stored user information including demographics and preferences
- **Eligibility_Score**: A numerical value (0-100) indicating how well a user matches a scheme
- **Document_Checklist**: A personalized list of documents required for scheme application
- **Regional_Language**: Any Indian language beyond Hindi (e.g., Tamil, Telugu, Bengali)

## Requirements

### Requirement 1: Voice Input Processing

**User Story:** As a rural citizen with limited digital literacy, I want to speak my query in my local language, so that I can interact with the system without typing.

#### Acceptance Criteria

1. WHEN a user provides voice input, THE Voice_Input_Module SHALL transcribe it to text using Amazon Transcribe
2. WHEN voice input is received, THE Voice_Input_Module SHALL support Hindi and at least one Regional_Language
3. WHEN transcription fails or produces low-confidence results, THE Voice_Input_Module SHALL request the user to repeat their input
4. WHEN voice input is successfully transcribed, THE Yojana_Mitra SHALL process the text for intent extraction

### Requirement 2: Multilingual Output Support

**User Story:** As a user who speaks a regional language, I want to receive information in my preferred language, so that I can understand the schemes clearly.

#### Acceptance Criteria

1. THE Voice_Output_Module SHALL support Hindi and at least one Regional_Language for text-to-speech conversion
2. WHEN generating scheme information, THE LLM_Service SHALL produce output in the user's selected language
3. WHEN converting text to speech, THE Voice_Output_Module SHALL use Amazon Polly with appropriate language settings
4. WHEN a user selects a language preference, THE Yojana_Mitra SHALL persist this preference in the User_Profile

### Requirement 3: User Profile Management

**User Story:** As a user, I want to provide my personal information once, so that the system can remember it for future interactions.

#### Acceptance Criteria

1. WHEN a new user interacts with the system, THE Yojana_Mitra SHALL collect basic demographic information (age, gender, location, income, occupation, caste category)
2. THE Yojana_Mitra SHALL store User_Profile data in Amazon DynamoDB
3. WHEN a returning user interacts with the system, THE Yojana_Mitra SHALL retrieve their existing User_Profile
4. WHEN a user requests to update their information, THE Yojana_Mitra SHALL modify the User_Profile in DynamoDB
5. THE Yojana_Mitra SHALL validate that required profile fields are present before performing eligibility matching

### Requirement 4: Scheme Data Management

**User Story:** As a system administrator, I want to maintain an up-to-date database of government schemes, so that users receive accurate information.

#### Acceptance Criteria

1. THE Yojana_Mitra SHALL store Scheme data in Amazon DynamoDB with structured eligibility criteria
2. WHEN storing a Scheme, THE Yojana_Mitra SHALL include fields for name, description, eligibility rules, required documents, benefits, and application process
3. THE Yojana_Mitra SHALL support querying schemes by category, department, and eligibility criteria
4. WHEN scheme data is updated, THE Yojana_Mitra SHALL reflect changes in subsequent eligibility matching operations

### Requirement 5: Hybrid Eligibility Matching

**User Story:** As a user, I want to discover schemes I'm eligible for based on my profile, so that I don't waste time on schemes I cannot access.

#### Acceptance Criteria

1. WHEN a user requests scheme recommendations, THE Eligibility_Engine SHALL first apply rule-based filtering using User_Profile attributes
2. WHEN rule-based filtering is complete, THE Eligibility_Engine SHALL use the LLM_Service to perform nuanced reasoning on borderline cases
3. WHEN calculating eligibility, THE Eligibility_Engine SHALL generate an Eligibility_Score (0-100) for each matching Scheme
4. THE Eligibility_Engine SHALL return schemes ranked by Eligibility_Score in descending order
5. WHEN no schemes match the user's profile, THE Eligibility_Engine SHALL suggest the closest alternatives with explanations

### Requirement 6: Eligibility Score Calculation

**User Story:** As a user, I want to understand how well I match each scheme, so that I can prioritize which schemes to apply for.

#### Acceptance Criteria

1. WHEN calculating an Eligibility_Score, THE Eligibility_Engine SHALL consider all matching criteria from the User_Profile
2. THE Eligibility_Engine SHALL assign higher scores to schemes where the user meets all mandatory criteria
3. THE Eligibility_Engine SHALL assign partial scores to schemes where the user meets some optional criteria
4. WHEN presenting schemes to users, THE Yojana_Mitra SHALL display the Eligibility_Score alongside each scheme
5. THE Eligibility_Engine SHALL ensure Eligibility_Score values are between 0 and 100 inclusive

### Requirement 7: LLM-Based Explanation and Simplification

**User Story:** As a user with limited education, I want scheme information explained in simple language, so that I can understand complex government terminology.

#### Acceptance Criteria

1. WHEN presenting scheme information, THE LLM_Service SHALL simplify complex government terminology into plain language
2. WHEN a user asks for clarification, THE LLM_Service SHALL provide explanations using Amazon Bedrock
3. THE LLM_Service SHALL adapt explanations to the user's selected language and literacy level
4. WHEN generating explanations, THE LLM_Service SHALL maintain factual accuracy while simplifying language

### Requirement 8: Document Checklist Generation

**User Story:** As a user ready to apply for a scheme, I want a personalized list of documents I need, so that I can prepare my application efficiently.

#### Acceptance Criteria

1. WHEN a user selects a specific Scheme, THE Yojana_Mitra SHALL generate a Document_Checklist based on the scheme requirements and User_Profile
2. THE Document_Checklist SHALL include only documents applicable to the user's specific situation
3. WHEN generating the Document_Checklist, THE Yojana_Mitra SHALL provide document names in the user's selected language
4. THE Document_Checklist SHALL include brief descriptions of each required document

### Requirement 9: API Gateway Integration

**User Story:** As a developer, I want a public API to access Yojana Mitra functionality, so that I can integrate it with various front-end applications.

#### Acceptance Criteria

1. THE Yojana_Mitra SHALL expose its functionality through AWS API Gateway
2. THE API Gateway SHALL provide endpoints for voice input processing, scheme search, eligibility checking, and profile management
3. WHEN receiving API requests, THE API Gateway SHALL route them to appropriate AWS Lambda functions
4. THE API Gateway SHALL implement rate limiting to prevent abuse
5. WHEN API errors occur, THE API Gateway SHALL return appropriate HTTP status codes and error messages

### Requirement 10: Lambda Function Architecture

**User Story:** As a system architect, I want serverless backend logic, so that the system scales automatically with demand.

#### Acceptance Criteria

1. THE Yojana_Mitra SHALL implement core business logic using AWS Lambda functions
2. THE Lambda functions SHALL handle voice processing, eligibility matching, profile management, and scheme retrieval
3. WHEN a Lambda function is invoked, it SHALL complete processing within the AWS Lambda timeout limits
4. THE Lambda functions SHALL use appropriate IAM roles to access DynamoDB, Bedrock, Transcribe, and Polly
5. WHEN errors occur in Lambda functions, they SHALL log detailed error information to CloudWatch

### Requirement 11: WhatsApp/SMS Support (Conceptual)

**User Story:** As a user without smartphone internet access, I want to interact with Yojana Mitra via WhatsApp or SMS, so that I can access scheme information using basic mobile services.

#### Acceptance Criteria

1. THE Yojana_Mitra SHALL provide conceptual design for WhatsApp integration using WhatsApp Business API
2. THE Yojana_Mitra SHALL provide conceptual design for SMS integration using Amazon SNS
3. WHEN designing messaging interfaces, THE Yojana_Mitra SHALL support text-based interactions with simplified commands
4. THE messaging interface design SHALL accommodate users with limited digital literacy through guided conversation flows

### Requirement 12: Error Handling and Resilience

**User Story:** As a user, I want the system to handle errors gracefully, so that I receive helpful feedback when something goes wrong.

#### Acceptance Criteria

1. WHEN a service error occurs, THE Yojana_Mitra SHALL provide user-friendly error messages in the user's selected language
2. WHEN external services (Transcribe, Polly, Bedrock) are unavailable, THE Yojana_Mitra SHALL retry with exponential backoff
3. IF retries fail, THE Yojana_Mitra SHALL inform the user and suggest alternative actions
4. THE Yojana_Mitra SHALL log all errors to CloudWatch for monitoring and debugging
5. WHEN data validation fails, THE Yojana_Mitra SHALL provide specific guidance on what information is needed

### Requirement 13: Data Privacy and Security

**User Story:** As a user, I want my personal information protected, so that my privacy is maintained.

#### Acceptance Criteria

1. THE Yojana_Mitra SHALL encrypt User_Profile data at rest in DynamoDB
2. THE Yojana_Mitra SHALL encrypt data in transit using HTTPS/TLS
3. THE Yojana_Mitra SHALL implement authentication for API access
4. THE Yojana_Mitra SHALL not store voice recordings beyond the transcription process
5. WHEN accessing user data, THE Yojana_Mitra SHALL enforce least-privilege access controls through IAM policies

### Requirement 14: Performance and Scalability

**User Story:** As a user, I want quick responses to my queries, so that I can efficiently find scheme information.

#### Acceptance Criteria

1. WHEN processing voice input, THE Voice_Input_Module SHALL complete transcription within 5 seconds for inputs up to 30 seconds long
2. WHEN performing eligibility matching, THE Eligibility_Engine SHALL return results within 3 seconds for a database of up to 1000 schemes
3. THE Yojana_Mitra SHALL support concurrent requests from multiple users without performance degradation
4. WHEN generating LLM responses, THE LLM_Service SHALL stream responses to reduce perceived latency
5. THE DynamoDB tables SHALL be configured with appropriate read/write capacity or on-demand billing to handle variable load
