# Getting Started with RSFlowHub

Welcome to RSFlowHub.

This guide helps you move from your first API key to your first successful API request.

## 1. Create Your RSFlowHub Account

Create an account at:

https://rsflowhub.com

After signing in, open the Developer Dashboard and create or copy your API key.

## 2. Keep Your API Key Secure

RSFlowHub uses an API key for authentication.

Use the `X-API-Key` header when making API requests.

Never commit your real API key to a public GitHub repository.

For local development, store your key in an environment variable or `.env` file.

Example:

    export RSFLOWHUB_API_KEY="rfh_live_your_actual_key_here"

## 3. Set the API Base URL

The current API base URL is:

    https://rsflowhub.com/api/v1

## 4. Make Your First API Request

You can start with the Chat API:

    curl -X POST "https://rsflowhub.com/api/v1/ai/chat" \
      -H "Content-Type: application/json" \
      -H "X-API-Key: $RSFLOWHUB_API_KEY" \
      -d '{
        "message": "Explain quantum computing in one sentence."
      }'

A successful request returns a JSON response containing `success`, `request_id`, `data`, and `meta`.

## 5. Explore the Available APIs

RSFlowHub provides multiple ready-to-use AI APIs, including:

- Chat Completion
- Translation
- Sentiment Analysis
- Text Summarization
- Grammar Fix
- PII Redaction
- JSON Extraction
- Spam Detection
- Intent Detection
- Email Analysis
- Review Analysis
- Support Ticket Analysis
- Content Generation
- AI Image Generation
- FAQ Matcher
- Knowledge Base RAG Q&A
- Account Usage & Credits

See the repository README for the complete API catalog and runnable examples.

## 6. Choose Your Development Language

The examples repository currently includes:

- cURL / Shell
- Python
- JavaScript / Node.js
- PHP
- iOS / Swift
- Android / Kotlin

Browse the repository folders to find the examples for your preferred language.

## 7. Test APIs with Postman

If you want to test the APIs without writing application code, use the provided Postman collection.

The repository includes:

- Postman Collection
- Postman Environment
- Postman setup instructions

## 8. Explore Real-World Examples

The repository also includes production-oriented examples for:

- AI customer support
- E-commerce search
- Content moderation and PII protection

These examples show how RSFlowHub APIs can be combined to build practical applications.

## Next Steps

After completing your first request:

- Explore the API catalog
- Try the API examples for your preferred language
- Import the Postman collection
- Explore real-world use cases
- Check the API documentation for detailed endpoint information

## Useful Links

RSFlowHub Website:

https://rsflowhub.com

API Playground:

https://rsflowhub.com/apis

Documentation:

https://rsflowhub.com/docs

Developer Dashboard:

https://rsflowhub.com/dashboard/api-keys

RSFlowHub Examples Repository:

https://github.com/RSFlowHub/rsflowhub-examples