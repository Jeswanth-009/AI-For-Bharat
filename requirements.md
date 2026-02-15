# Requirements Document

## Introduction

CodeSensei is a VS Code extension designed to help students understand code through multi-layered explanations delivered in Hinglish (a mix of Hindi and English). The extension leverages AWS Bedrock with Claude 3.5 Sonnet to provide four distinct explanation layers: literal translation, design pattern identification, common mistake warnings, and Socratic questioning. The backend infrastructure uses AWS Lambda and API Gateway to process explanation requests.

## Glossary

- **CodeSensei_Extension**: The VS Code extension that provides code explanation functionality
- **Explanation_Service**: The AWS Lambda function that processes code and generates explanations
- **API_Gateway**: AWS API Gateway that routes requests from the extension to the Lambda function
- **Bedrock_Client**: AWS Bedrock service client that interfaces with Claude 3.5 Sonnet
- **Code_Selection**: The portion of code selected by the user for explanation
- **Hinglish**: A linguistic blend of Hindi and English commonly used in Indian education
- **Explanation_Layer**: One of four explanation types (Literal, Design Pattern, Common Mistakes, Socratic Questions)

## Requirements

### Requirement 1: Code Selection and Explanation Request

**User Story:** As a student, I want to select code in my editor and request an explanation, so that I can understand what the code does.

#### Acceptance Criteria

1. WHEN a user selects code in the VS Code editor, THE CodeSensei_Extension SHALL enable the explanation command
2. WHEN a user invokes the explanation command, THE CodeSensei_Extension SHALL send the selected code to the Explanation_Service
3. WHEN no code is selected, THE CodeSensei_Extension SHALL display an error message prompting the user to select code
4. WHEN the code selection exceeds 5000 characters, THE CodeSensei_Extension SHALL display a warning message about potential processing delays

### Requirement 2: Four-Layer Explanation Generation

**User Story:** As a student, I want to receive explanations in four different layers, so that I can understand code at multiple levels of depth.

#### Acceptance Criteria

1. WHEN the Explanation_Service receives a code snippet, THE Bedrock_Client SHALL generate a Literal explanation describing what the code does line-by-line
2. WHEN the Explanation_Service receives a code snippet, THE Bedrock_Client SHALL generate a Design Pattern explanation identifying architectural patterns used
3. WHEN the Explanation_Service receives a code snippet, THE Bedrock_Client SHALL generate a Common Mistakes explanation highlighting potential pitfalls
4. WHEN the Explanation_Service receives a code snippet, THE Bedrock_Client SHALL generate Socratic Questions to encourage deeper thinking
5. THE Explanation_Service SHALL return all four explanation layers in a structured format

### Requirement 3: Hinglish Language Output

**User Story:** As an Indian student, I want explanations in Hinglish, so that I can understand concepts in a familiar linguistic style.

#### Acceptance Criteria

1. WHEN generating explanations, THE Bedrock_Client SHALL use Hinglish (Hindi-English mix) as the output language
2. WHEN generating explanations, THE Bedrock_Client SHALL use Roman script for Hindi words
3. THE Bedrock_Client SHALL maintain technical terms in English while using Hinglish for explanatory text

### Requirement 4: AWS Bedrock Integration

**User Story:** As a system administrator, I want the extension to use AWS Bedrock with Claude 3.5 Sonnet, so that we leverage powerful AI capabilities for code explanation.

#### Acceptance Criteria

1. WHEN the Explanation_Service initializes, THE Bedrock_Client SHALL authenticate with AWS Bedrock using IAM credentials
2. WHEN generating explanations, THE Explanation_Service SHALL invoke Claude 3.5 Sonnet through the Bedrock_Client
3. IF the Bedrock_Client fails to connect, THEN THE Explanation_Service SHALL return an error message with connection details
4. WHEN the Bedrock_Client receives a response, THE Explanation_Service SHALL parse the structured explanation layers

### Requirement 5: Backend API Architecture

**User Story:** As a developer, I want a scalable backend architecture, so that the extension can handle multiple concurrent requests efficiently.

#### Acceptance Criteria

1. THE API_Gateway SHALL expose a REST endpoint for explanation requests
2. WHEN the API_Gateway receives a request, THE API_Gateway SHALL route it to the Explanation_Service Lambda function
3. WHEN the Explanation_Service completes processing, THE API_Gateway SHALL return the response to the CodeSensei_Extension
4. THE API_Gateway SHALL enforce request size limits of 10MB
5. THE Explanation_Service SHALL process requests within 30 seconds or return a timeout error

### Requirement 6: Explanation Display in VS Code

**User Story:** As a student, I want to view explanations in an organized format within VS Code, so that I can easily navigate between different explanation layers.

#### Acceptance Criteria

1. WHEN explanations are received, THE CodeSensei_Extension SHALL display them in a dedicated webview panel
2. THE CodeSensei_Extension SHALL organize explanations into four collapsible sections corresponding to each layer
3. WHEN a user clicks on a section header, THE CodeSensei_Extension SHALL expand or collapse that explanation layer
4. THE CodeSensei_Extension SHALL display the original code snippet alongside the explanations for reference

### Requirement 7: Error Handling and User Feedback

**User Story:** As a student, I want clear error messages when something goes wrong, so that I understand what happened and how to proceed.

#### Acceptance Criteria

1. IF the API_Gateway is unreachable, THEN THE CodeSensei_Extension SHALL display a network connectivity error message
2. IF the Explanation_Service returns an error, THEN THE CodeSensei_Extension SHALL display the error message to the user
3. WHEN processing an explanation request, THE CodeSensei_Extension SHALL display a loading indicator
4. IF the request times out, THEN THE CodeSensei_Extension SHALL display a timeout message and suggest retrying with smaller code selections

### Requirement 8: AWS Lambda Function Configuration

**User Story:** As a system administrator, I want the Lambda function properly configured, so that it can handle explanation requests reliably.

#### Acceptance Criteria

1. THE Explanation_Service SHALL have a timeout configuration of 30 seconds
2. THE Explanation_Service SHALL have memory allocation of at least 512MB
3. THE Explanation_Service SHALL have IAM permissions to invoke AWS Bedrock
4. WHEN the Explanation_Service encounters an unhandled exception, THE Explanation_Service SHALL log the error and return a structured error response

### Requirement 9: Extension Configuration

**User Story:** As a user, I want to configure AWS credentials and region settings, so that the extension can connect to my AWS account.

#### Acceptance Criteria

1. THE CodeSensei_Extension SHALL provide configuration settings for API Gateway endpoint URL
2. THE CodeSensei_Extension SHALL provide configuration settings for AWS region
3. WHEN configuration settings are missing, THE CodeSensei_Extension SHALL display a setup wizard prompting for required values
4. THE CodeSensei_Extension SHALL validate the API Gateway endpoint URL format before saving

### Requirement 10: Response Caching

**User Story:** As a student, I want faster responses for previously explained code, so that I don't wait unnecessarily for repeated explanations.

#### Acceptance Criteria

1. WHEN the CodeSensei_Extension receives an explanation, THE CodeSensei_Extension SHALL cache it locally using the code content as the key
2. WHEN a user requests an explanation for previously explained code, THE CodeSensei_Extension SHALL return the cached explanation immediately
3. THE CodeSensei_Extension SHALL limit the cache size to 50 entries
4. WHEN the cache exceeds 50 entries, THE CodeSensei_Extension SHALL remove the least recently used entry
