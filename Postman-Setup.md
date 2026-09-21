# Postman Setup

Postman can be used to test RSFlowHub APIs without writing application code.

The RSFlowHub examples repository includes a Postman collection and environment for API testing.

## Prerequisites

Before using the Postman collection, you need:

- An RSFlowHub account
- An RSFlowHub API key
- Postman installed on your computer

## 1. Install Postman

Download and install Postman from:

https://www.postman.com/downloads/

## 2. Get the RSFlowHub Postman Files

Open the `postman` directory in the RSFlowHub examples repository.

The directory contains the files required to import the RSFlowHub API collection and environment.

Repository:

https://github.com/RSFlowHub/rsflowhub-examples

## 3. Import the Collection

In Postman:

1. Open Postman.
2. Select **Import**.
3. Select the RSFlowHub Postman collection file.
4. Confirm the import.

The collection contains example requests for testing RSFlowHub APIs.

## 4. Import the Environment

Import the RSFlowHub Postman environment from the same repository.

After importing the environment, select it from the environment selector in Postman.

## 5. Configure Your API Key

Open the imported environment and set your API key variable.

Example:

    RSFLOWHUB_API_KEY = YOUR_API_KEY

Replace `YOUR_API_KEY` with your actual API key.

Do not commit or share an environment file containing a real API key.

## 6. Authentication

RSFlowHub API requests use Bearer authentication.

The request should include:

    Authorization: Bearer YOUR_API_KEY

Postman can use the environment variable to automatically provide the API key.

## 7. Send Your First Request

Start with the Chat API request included in the collection.

The Chat API endpoint is:

    POST https://rsflowhub.com/api/v1/ai/chat

Example request body:

    {
      "message": "Hello from Postman"
    }

Click **Send** to execute the request.

## 8. Check the Response

A successful request returns a JSON response containing the API result and request metadata.

Use the `request_id` from the response when troubleshooting a specific request.

## Testing Other APIs

After testing the Chat API, explore other requests included in the Postman collection.

You can use Postman to test:

- Chat
- FAQ Matcher
- FAQ Collections
- Knowledge Bases
- Other available RSFlowHub APIs

## Troubleshooting

If a request fails, check:

- The correct Postman environment is selected.
- Your API key is configured correctly.
- The `Authorization` header is present.
- The request URL is correct.
- The request body contains the required fields.
- Your RSFlowHub account has sufficient credits.

For more information, see:

- API Authentication
- Error Handling & Troubleshooting
- Chat API
- FAQ & Knowledge Base Guide

## Security

Never publish a Postman environment containing a real production API key.

If an API key is accidentally exposed, revoke or rotate it from your RSFlowHub dashboard.

## Useful Links

RSFlowHub:

https://rsflowhub.com

API Documentation:

https://rsflowhub.com/docs

API Keys:

https://rsflowhub.com/dashboard/api-keys

Examples Repository:

https://github.com/RSFlowHub/rsflowhub-examples