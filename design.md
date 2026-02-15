# Design Document: CodeSensei VS Code Extension

## Overview

CodeSensei is a VS Code extension that provides multi-layered code explanations in Hinglish for students. The system consists of two main components: a VS Code extension (frontend) and an AWS serverless backend. The extension captures code selections, sends them to an AWS Lambda function via API Gateway, which then uses AWS Bedrock (Claude 3.5 Sonnet) to generate four types of explanations: Literal, Design Pattern, Common Mistakes, and Socratic Questions.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    A[VS Code Extension] -->|HTTPS| B[API Gateway]
    B -->|Invoke| C[Lambda Function]
    C -->|Bedrock API| D[AWS Bedrock<br/>Claude 3.5 Sonnet]
    D -->|Response| C
    C -->|Response| B
    B -->|Response| A
    A -->|Display| E[Webview Panel]
    A -->|Cache| F[Local Storage]
```

### Component Architecture

The system follows a client-server architecture with three tiers:

1. **Presentation Tier**: VS Code Extension with webview UI
2. **API Tier**: AWS API Gateway for request routing
3. **Processing Tier**: AWS Lambda with Bedrock integration

## Components and Interfaces

### 1. VS Code Extension (TypeScript)

**Responsibilities:**
- Register commands and UI elements
- Capture code selections
- Manage API communication
- Display explanations in webview
- Handle caching and configuration

**Key Modules:**

**Extension Activation Module:**
```typescript
interface ExtensionContext {
  subscriptions: Disposable[];
  globalState: Memento;
  extensionPath: string;
}

function activate(context: ExtensionContext): void
```

**Command Handler Module:**
```typescript
interface CodeSelection {
  text: string;
  language: string;
  fileName: string;
}

function handleExplainCommand(): Promise<void>
function getSelectedCode(): CodeSelection | null
```

**API Client Module:**
```typescript
interface ExplanationRequest {
  code: string;
  language: string;
}

interface ExplanationResponse {
  literal: string;
  designPattern: string;
  commonMistakes: string;
  socraticQuestions: string;
}

class ApiClient {
  constructor(endpoint: string, region: string)
  async requestExplanation(request: ExplanationRequest): Promise<ExplanationResponse>
}
```

**Cache Manager Module:**
```typescript
interface CacheEntry {
  key: string;
  value: ExplanationResponse;
  timestamp: number;
}

class CacheManager {
  constructor(storage: Memento, maxSize: number)
  get(code: string): ExplanationResponse | null
  set(code: string, explanation: ExplanationResponse): void
  clear(): void
}
```

**Webview Manager Module:**
```typescript
interface WebviewContent {
  code: string;
  explanations: ExplanationResponse;
}

class WebviewManager {
  constructor(context: ExtensionContext)
  show(content: WebviewContent): void
  dispose(): void
}
```

### 2. AWS Lambda Function (Python)

**Responsibilities:**
- Receive explanation requests from API Gateway
- Invoke AWS Bedrock with Claude 3.5 Sonnet
- Parse and structure AI responses
- Handle errors and timeouts

**Key Modules:**

**Lambda Handler:**
```python
def lambda_handler(event: Dict[str, Any], context: LambdaContext) -> Dict[str, Any]:
    # Entry point for Lambda function
    # Returns API Gateway compatible response
```

**Bedrock Client:**
```python
class BedrockClient:
    def __init__(self, region: str):
        # Initialize boto3 bedrock-runtime client
    
    def generate_explanation(self, code: str, language: str) -> ExplanationResponse:
        # Invoke Claude 3.5 Sonnet with structured prompt
```

**Prompt Builder:**
```python
class PromptBuilder:
    @staticmethod
    def build_explanation_prompt(code: str, language: str) -> str:
        # Construct prompt for four-layer explanation in Hinglish
```

**Response Parser:**
```python
class ResponseParser:
    @staticmethod
    def parse_bedrock_response(response: Dict[str, Any]) -> ExplanationResponse:
        # Extract and structure the four explanation layers
```

### 3. AWS API Gateway

**Configuration:**
- REST API with single POST endpoint: `/explain`
- Request/response models for validation
- CORS enabled for VS Code extension
- Request size limit: 10MB
- Integration timeout: 30 seconds

**Request Model:**
```json
{
  "code": "string",
  "language": "string"
}
```

**Response Model:**
```json
{
  "literal": "string",
  "designPattern": "string",
  "commonMistakes": "string",
  "socraticQuestions": "string"
}
```

## Data Models

### ExplanationRequest
```typescript
{
  code: string;          // The code snippet to explain (max 5000 chars)
  language: string;      // Programming language identifier
}
```

### ExplanationResponse
```typescript
{
  literal: string;           // Line-by-line explanation
  designPattern: string;     // Design pattern identification
  commonMistakes: string;    // Potential pitfalls
  socraticQuestions: string; // Thought-provoking questions
}
```

### CacheEntry
```typescript
{
  key: string;              // SHA-256 hash of code content
  value: ExplanationResponse;
  timestamp: number;        // Unix timestamp
}
```

### Configuration
```typescript
{
  apiEndpoint: string;      // API Gateway URL
  region: string;           // AWS region
  cacheEnabled: boolean;    // Enable/disable caching
  maxCacheSize: number;     // Maximum cache entries (default: 50)
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Command Enablement Based on Selection

*For any* code editor state, when code is selected, the explanation command should be enabled, and when no code is selected, the command should be disabled.

**Validates: Requirements 1.1**

### Property 2: API Request Contains Selected Code

*For any* valid code selection, invoking the explanation command should result in an API request containing that exact code content.

**Validates: Requirements 1.2**

### Property 3: Complete Four-Layer Response Structure

*For any* code snippet sent to the Explanation Service, the response should contain all four non-empty explanation layers: literal, designPattern, commonMistakes, and socraticQuestions.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 4: Hinglish Output in Roman Script

*For any* generated explanation, the text should use Roman script (no Devanagari characters) and contain a mix of Hindi and English words.

**Validates: Requirements 3.1, 3.2**

### Property 5: Correct Model Invocation

*For any* explanation request processed by the Explanation Service, the Bedrock API call should specify Claude 3.5 Sonnet as the model identifier.

**Validates: Requirements 4.2**

### Property 6: Connection Error Handling

*For any* Bedrock connection failure, the Explanation Service should return a structured error response containing connection details.

**Validates: Requirements 4.3**

### Property 7: API Gateway Round-Trip

*For any* valid explanation request sent to the API Gateway, a response should be returned to the extension (either success or error).

**Validates: Requirements 5.2, 5.3**

### Property 8: Webview Content Completeness

*For any* explanation response received, the webview should display all four explanation sections plus the original code snippet.

**Validates: Requirements 6.1, 6.2, 6.4**

### Property 9: Network Error Display

*For any* network connectivity failure when calling the API, the extension should display a network error message to the user.

**Validates: Requirements 7.1**

### Property 10: Error Message Propagation

*For any* error response from the Explanation Service, the extension should display that error message to the user.

**Validates: Requirements 7.2**

### Property 11: Loading State During Request

*For any* explanation request in progress, the extension should display a loading indicator until the request completes or fails.

**Validates: Requirements 7.3**

### Property 12: Timeout Error Handling

*For any* request that times out, the extension should display a timeout message suggesting retry with smaller code selections.

**Validates: Requirements 7.4**

### Property 13: Exception Error Response

*For any* unhandled exception in the Explanation Service, the Lambda function should return a structured error response with error details.

**Validates: Requirements 8.4**

### Property 14: Missing Configuration Detection

*For any* extension activation with missing required configuration (API endpoint or region), the setup wizard should be displayed.

**Validates: Requirements 9.3**

### Property 15: URL Validation

*For any* API endpoint URL string, the extension should validate its format and reject invalid URLs before saving to configuration.

**Validates: Requirements 9.4**

### Property 16: Cache Storage After Response

*For any* explanation response received, the extension should store it in the local cache with the code content as the key.

**Validates: Requirements 10.1**

### Property 17: Cache Retrieval Round-Trip

*For any* code snippet that has been explained and cached, requesting an explanation again should return the cached result without making an API call.

**Validates: Requirements 10.2**

### Property 18: Cache Size Limit

*For any* sequence of cache operations, the cache should never exceed 50 entries.

**Validates: Requirements 10.3**

### Property 19: LRU Cache Eviction

*For any* cache at maximum capacity (50 entries), adding a new entry should remove the least recently used entry.

**Validates: Requirements 10.4**

## Error Handling

### Extension Error Handling

**Network Errors:**
- Catch HTTP request failures and display user-friendly messages
- Distinguish between network unreachable, timeout, and server errors
- Provide actionable suggestions (check internet, retry, reduce code size)

**Validation Errors:**
- Validate code selection before sending (non-empty, size limits)
- Validate configuration before making requests
- Display clear error messages for validation failures

**API Errors:**
- Parse error responses from Lambda function
- Display error messages from the backend
- Log errors for debugging purposes

### Lambda Function Error Handling

**Bedrock API Errors:**
- Catch authentication failures (invalid credentials)
- Catch throttling errors (rate limits exceeded)
- Catch model invocation errors (invalid input, model unavailable)
- Return structured error responses with error codes and messages

**Input Validation:**
- Validate request payload structure
- Validate code content (non-empty, reasonable size)
- Return 400 Bad Request for invalid inputs

**Timeout Handling:**
- Set Lambda timeout to 30 seconds
- Monitor execution time and return early if approaching timeout
- Return 504 Gateway Timeout if processing takes too long

**Exception Handling:**
- Wrap all processing in try-catch blocks
- Log exceptions with full stack traces
- Return 500 Internal Server Error with sanitized error messages

### Error Response Format

All errors should follow a consistent structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": "Additional context (optional)"
  }
}
```

## Testing Strategy

### Dual Testing Approach

The CodeSensei extension requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of code explanations
- Edge cases (empty selections, oversized code, special characters)
- Error conditions (network failures, invalid responses)
- Integration points (VS Code API, AWS SDK)
- Configuration management

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Cache behavior across many operations
- Response structure validation across diverse code samples
- Error handling across various failure scenarios

### Testing Framework Selection

**VS Code Extension (TypeScript):**
- Unit testing: Jest or Mocha with Chai
- Property-based testing: fast-check
- VS Code API mocking: @vscode/test-electron
- Minimum 100 iterations per property test

**AWS Lambda (Python):**
- Unit testing: pytest
- Property-based testing: Hypothesis
- AWS SDK mocking: moto or boto3 stubber
- Minimum 100 iterations per property test

### Property Test Configuration

Each property-based test must:
1. Run minimum 100 iterations to ensure comprehensive input coverage
2. Include a comment tag referencing the design property
3. Use the format: `# Feature: code-sensei, Property {N}: {property description}`

Example:
```typescript
// Feature: code-sensei, Property 3: Complete Four-Layer Response Structure
test('explanation response contains all four layers', () => {
  fc.assert(
    fc.property(fc.string(), async (code) => {
      const response = await explainCode(code);
      expect(response.literal).toBeTruthy();
      expect(response.designPattern).toBeTruthy();
      expect(response.commonMistakes).toBeTruthy();
      expect(response.socraticQuestions).toBeTruthy();
    }),
    { numRuns: 100 }
  );
});
```

### Test Coverage Goals

- Extension code: 80% line coverage minimum
- Lambda function: 80% line coverage minimum
- All correctness properties implemented as property-based tests
- All error paths covered by unit tests
- Integration tests for end-to-end flows

### Mock Strategy

**Extension Testing:**
- Mock VS Code API (window, workspace, commands)
- Mock HTTP client for API calls
- Mock cache storage

**Lambda Testing:**
- Mock Bedrock client responses
- Mock AWS SDK calls
- Use sample code snippets for testing

### Continuous Integration

- Run all tests on every commit
- Fail builds if coverage drops below threshold
- Run property tests with increased iterations (1000+) in CI
- Include integration tests in CI pipeline
