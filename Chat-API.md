# Chat API

The RSFlowHub Chat API allows applications to send messages to an AI model and receive a generated response through a simple REST API.

## Endpoint

    POST https://rsflowhub.com/api/v1/ai/chat

## Authentication

Include your RSFlowHub API key using the `X-API-Key` header.

    X-API-Key: YOUR_API_KEY

For more information, see the [API Authentication](API-Authentication) guide.

## Request Headers

    Content-Type: application/json
    X-API-Key: YOUR_API_KEY

## Request Body

The basic request requires a `message`.

Example:

    {
      "message": "Explain quantum computing in one sentence."
    }

## cURL Example

    curl -X POST "https://rsflowhub.com/api/v1/ai/chat" \
      -H "Content-Type: application/json" \
      -H "X-API-Key: YOUR_API_KEY" \
      -d '{
        "message": "Explain quantum computing in one sentence."
      }'

## JavaScript Example

    const response = await fetch("https://rsflowhub.com/api/v1/ai/chat", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-API-Key": process.env.RSFLOWHUB_API_KEY
      },
      body: JSON.stringify({
        message: "Explain quantum computing in one sentence."
      })
    });

    const data = await response.json();

    console.log(data);

## Python Example

    import os
    import requests

    api_key = os.environ["RSFLOWHUB_API_KEY"]

    response = requests.post(
        "https://rsflowhub.com/api/v1/ai/chat",
        headers={
            "Content-Type": "application/json",
            "X-API-Key": api_key
        },
        json={
            "message": "Explain quantum computing in one sentence."
        }
    )

    print(response.json())

## PHP Example

    <?php

    $apiKey = getenv("RSFLOWHUB_API_KEY");

    $ch = curl_init("https://rsflowhub.com/api/v1/ai/chat");

    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_HTTPHEADER => [
            "Content-Type: application/json",
            "X-API-Key: " . $apiKey
        ],
        CURLOPT_POSTFIELDS => json_encode([
            "message" => "Explain quantum computing in one sentence."
        ])
    ]);

    $response = curl_exec($ch);

    curl_close($ch);

    echo $response;

## Response

A successful response includes the API result together with request metadata.

Typical response structure:

    {
      "success": true,
      "request_id": "REQUEST_ID",
      "data": {
        "response": "AI generated response"
      },
      "meta": {}
    }

The exact response fields may vary depending on the current API implementation.

## Request ID

Successful API responses include a `request_id`.

Keep this value when troubleshooting API requests or contacting RSFlowHub support.

## Error Handling

If the request fails, check:

- API key authentication
- Request endpoint
- Request method
- JSON request body
- Required fields
- Account credits or usage limits

For general troubleshooting, see the Error Handling & Troubleshooting guide.

## Security

Do not expose your production API key in frontend JavaScript or public source code.

For browser-based applications, send requests through your backend so your API key remains private.

## More Examples

For additional language examples, see the RSFlowHub examples repository.

Available examples include:

- cURL
- Python
- JavaScript
- PHP
- iOS / Swift
- Android / Kotlin

## Next Steps

After testing the Chat API, explore the FAQ Matcher API and other RSFlowHub APIs.