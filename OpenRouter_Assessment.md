# Lesson 5 Assessment
## OpenRouter Integration (Accessing Diverse LLMs for AI Agents)

## 1. Assessment Overview

This assessment evaluates your ability to design, build, test, document, and demonstrate a production-ready AI routing workflow using the OpenRouter API together with n8n (or an equivalent workflow automation platform) and Node.js where required.

You will implement a Dynamic LLM Failover and Content Routing Agent that receives a user inquiry, routes the request to a low-cost language model through OpenRouter, validates that the response meets the required structured JSON format, and automatically switches to a high-capability fallback model whenever the primary model fails or returns an invalid response.

The workflow should also capture token usage metrics, log the model used to generate the response, and demonstrate reliable AI request routing.

The assessment is based on the OpenRouter Requirement Document, Concept Guide, Implementation Plan, and Test Plan covered in this lesson.

## 2. Assessment Objective

Demonstrate your ability to build an intelligent AI routing workflow that:

- Authenticates securely using an OpenRouter API Key.
- Sends prompts through the unified OpenRouter Chat Completions API.
- Routes requests to a low-cost or free LLM as the primary model.
- Validates that the returned response follows the required JSON structure.
- Automatically switches to a high-capability fallback model when the primary request fails or returns an invalid response.
- Extracts and stores token usage metrics.
- Logs the model and provider used to generate the response.
- Tests, validates, and documents the complete workflow.

## 3. Prerequisites

Before starting this assessment, ensure that you have:

- Reviewed the OpenRouter Requirement Document and Concept Guide.
- Completed the OpenRouter Implementation Plan.
- Created an OpenRouter developer account.
- Generated and securely stored an OpenRouter API Key.
- Installed Postman for API testing.
- Installed Node.js (for failover implementation).
- Installed and configured n8n (or an equivalent workflow automation platform).
- Created a public GitHub repository for project submission.

## 4. Assessment Tasks

### Exercise 1 – Configure the OpenRouter Developer Environment

- Configure the OpenRouter environment required for the integration.
- Verify that your solution includes:
  - OpenRouter Developer Account
  - Valid OpenRouter API Key
  - Configured HTTP-Referer header
  - Configured X-Title header
  - Successful API authentication
- Confirm authentication by successfully executing a Chat Completions request through the OpenRouter API.

### Exercise 2 – Query a Primary Large Language Model

- Verify OpenRouter API connectivity by sending a request to a primary language model.
- Your implementation should:
  - Create a POST request to the OpenRouter Chat Completions endpoint.
  - Authenticate using the OpenRouter API Key.
  - Configure the required request headers.
  - Send a prompt to a supported free model (or openrouter/free).
  - Verify that the API returns a successful response.
  - Display the generated response located in `choices[0].message.content`.

### Exercise 3 – Implement Programmatic Model Failover

- Implement automatic model failover using Node.js.
- Your implementation should:
  - Configure a primary model and a fallback model.
  - Send requests through the OpenRouter Chat Completions API.
  - Detect API failures such as invalid models, HTTP 429 responses, or server errors.
  - Automatically retry the request using the fallback model.
  - Return the successful response from the fallback model.
  - Demonstrate the failover by intentionally configuring an invalid primary model.

### Exercise 4 – Generate Structured JSON Responses

- Configure the API to return structured JSON instead of natural language.
- Your implementation should:
  - Configure the `response_format` parameter using `json_object`.
  - Provide a system prompt instructing the model to return only valid JSON.
  - Send a sample review prompt to the model.
  - Verify that the response inside `choices[0].message.content` contains a valid JSON object.
  - Confirm that the JSON includes the required fields:
    - `product_name`
    - `rating_score`

### Exercise 5 – Parse and Monitor Token Usage Metrics

- Extract usage statistics returned by the OpenRouter API.
- Your implementation should:
  - Execute the same structured JSON request.
  - Parse the usage object returned by OpenRouter.
  - Store the following values as workflow variables in n8n (or an equivalent automation platform):
    - Prompt Tokens
    - Completion Tokens
    - Total Tokens
    - Request Cost
    - Model Name
    - Provider Name
  - Verify that the workflow successfully captures and displays these values for monitoring purposes.

## 5. Practical Assessment Checklist

- [ ] Configured OpenRouter developer account
- [ ] Generated and verified OpenRouter API Key
- [ ] Configured HTTP-Referer and X-Title headers
- [ ] Successfully authenticated with OpenRouter
- [ ] Built primary AI request workflow
- [ ] Successfully queried a low-cost or free LLM
- [ ] Configured structured JSON output
- [ ] Validated JSON response successfully
- [ ] Implemented automatic failover routing
- [ ] Verified fallback model execution
- [ ] Extracted token usage metrics
- [ ] Logged model and provider information
- [ ] Successfully tested complete workflow
- [ ] Documented workflow
- [ ] Prepared GitHub repository
- [ ] Recorded demonstration video

## 6. Assessment Success Criteria

To successfully complete this assessment, your solution must:

- Successfully authenticate every OpenRouter API request.
- Route prompts through the OpenRouter unified API.
- Use a low-cost or free model as the primary model.
- Validate structured JSON responses before continuing processing.
- Automatically switch to a fallback model when failures occur.
- Capture and log token usage metrics.
- Record the responding model and provider.
- Successfully demonstrate the complete routing workflow through testing.
- Submit all required deliverables.

## 7. Required Deliverables

| Deliverable | Required |
|---|---|
| Loom/YouTube Demonstration Video | Mandatory |
| Public GitHub Repository | Mandatory |
| Workflow Documentation (README) | Mandatory |
| Description / Additional Comments | Recommended |
| Postman Collection | Recommended |
| n8n Workflow Export | Recommended |
| Supporting Documents (JSON/PDF if applicable) | Optional |

## 8. Submission Guidelines

After completing the assessment, submit the following through the LMS:

A Loom or YouTube video demonstrating:

- OpenRouter account and API key configuration
- API authentication
- Primary model execution
- Structured JSON output generation
- Automatic model failover
- Token usage extraction
- Workflow execution in n8n or equivalent platform
- Verification of successful AI routing

A public GitHub repository containing:

- Node.js failover implementation
- n8n workflow export(s)
- Postman collection
- README with setup instructions
- Environment variable configuration
- Sample request payloads
- Project documentation

In the Description field, mention:

- Challenges encountered
- How they were resolved
- Assumptions made
- Known limitations
- Additional features implemented

## 9. Final Submission Checklist

- [ ] Completed all assessment exercises
- [ ] Verified OpenRouter authentication
- [ ] Verified primary model execution
- [ ] Verified structured JSON output
- [ ] Verified automatic failover
- [ ] Verified fallback model response
- [ ] Verified token usage extraction
- [ ] Verified workflow execution
- [ ] Successfully tested the complete solution
- [ ] Pushed latest project to GitHub
- [ ] Verified GitHub repository is public
- [ ] Uploaded Loom/YouTube demonstration video
- [ ] Added project documentation
- [ ] Reviewed all deliverables before submission

## 10. Important Note

Before clicking Submit in the LMS, ensure that you have provided:

- A Loom or YouTube video demonstrating the complete Dynamic LLM Failover and Content Routing Agent, including primary model execution, structured JSON validation, automatic failover, and token usage monitoring.
- A public GitHub repository containing the Node.js failover implementation, n8n workflow export(s), Postman collection, project documentation, setup instructions, environment variable configuration, and sample request payloads.
- Additional comments describing any challenges encountered, how they were resolved, assumptions made, known limitations, or additional enhancements implemented.

Submissions without the required demonstration video or an accessible public GitHub repository may be considered incomplete and may not be evaluated.
