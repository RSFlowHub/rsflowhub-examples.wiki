# API Authentication

RSFlowHub APIs use API key authentication to protect API access.

Your API key is required when making requests to RSFlowHub APIs.

## API Key Header

Send your RSFlowHub API key using the `Authorization` header.

    Authorization: Bearer YOUR_API_KEY

Replace `YOUR_API_KEY` with your actual RSFlowHub API key.

## Get Your API Key

1. Sign in to your RSFlowHub account.
2. Open the Developer Dashboard.
3. Go to API Keys.
4. Create or copy your API key.
5. Use the key in your API requests.

API Keys:

https://rsflowhub.com/dashboard/api-keys

## Example Request

Example using cURL:

    curl -X POST "https://rsflowhub.com/api/v1/ai/chat" \
      -H "Content-Type: application/json" \
      -H "Authorization: YOUR_API_KEY" \
      -d '{
        "message": "Hello from RSFlowHub"
      }'

Replace `YOUR_API_KEY` with your actual API key.

## Keep Your API Key Secure

Treat your API key like a password.

Do not:

- Commit API keys to public GitHub repositories
- Share API keys in public issues or forums
- Include real API keys in screenshots
- Hard-code production API keys in frontend JavaScript
- Store production API keys in publicly accessible files

For applications with a frontend, keep the API key on your backend and make API requests from your server.

## Environment Variables

For local development, environment variables are recommended.

Example:

    RSFLOWHUB_API_KEY=your_api_key_here

Your application can then read the API key from the environment instead of storing it directly in source code.

## Authentication Errors

If your request is rejected because of authentication, check:

- The `Authorization` header is present.
- The API key is correct.
- The API key has not been revoked.
- There are no extra spaces or characters in the key.
- You are using the correct RSFlowHub API endpoint.

### 401 Unauthorized

A `401 Unauthorized` response generally indicates that the request could not be authenticated.

Check your API key and authentication header before retrying the request.

## Example Header

    Authorization: rfh_live_your_api_key

Never publish a real API key in documentation or source code.

## Next Steps

After configuring authentication, continue with:

- Chat API
- FAQ Matcher API
- API Examples
- Postman Setup
- Error Handling & Troubleshooting

For a complete list of available APIs, see the main repository README.

## Security Reminder

If you accidentally expose an API key publicly, revoke or rotate the affected key from your RSFlowHub dashboard and create a new one.