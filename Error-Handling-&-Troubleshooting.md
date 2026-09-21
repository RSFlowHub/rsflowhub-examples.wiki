# Error Handling & Troubleshooting

This guide explains common RSFlowHub API errors and the steps you can take to troubleshoot failed requests.

## HTTP Status Codes

RSFlowHub APIs use standard HTTP status codes.

| Status Code | Meaning | What to Check |
|---|---|---|
| 200 | Success | Request completed successfully |
| 400 | Bad Request | Check JSON body and request parameters |
| 401 | Unauthorized | Check API authentication |
| 402 | Payment Required | Check available credits |
| 422 | Validation Error | Check required fields and parameter values |
| 429 | Too Many Requests | Slow down requests and retry later |
| 500 | Server Error | Retry the request and check the request ID |
| 503 | Service Unavailable | Retry after a short delay |

## 400 Bad Request

A `400 Bad Request` response usually means that the request could not be processed because of an invalid request format or input.

Check:

- JSON syntax
- Request body structure
- Required fields
- API endpoint
- HTTP method
- Content-Type header

Example header:

    Content-Type: application/json

## 401 Unauthorized

A `401 Unauthorized` response indicates an authentication problem.

Check:

- Your API key is correct.
- The API key is active.
- The `Authorization` header is present.
- The header uses Bearer authentication.

Correct format:

    Authorization: Bearer YOUR_API_KEY

Do not include extra spaces or characters in the API key.

## 402 Payment Required

A `402 Payment Required` response can indicate that your account does not have enough available credits to complete the request.

Check your account usage and available credits from the RSFlowHub dashboard.

## 422 Validation Error

A `422 Validation Error` means that one or more request parameters did not pass validation.

Check:

- Required parameters
- Parameter names
- Data types
- Allowed values
- Maximum input lengths

Read the error response carefully to identify the invalid field.

## 429 Too Many Requests

A `429 Too Many Requests` response indicates that the API rate limit has been reached.

Recommended approach:

1. Stop sending requests temporarily.
2. Check the `Retry-After` response header if provided.
3. Wait before sending another request.
4. Use exponential backoff for automated retries.

Example retry delays:

    1 second
    2 seconds
    4 seconds
    8 seconds

Avoid sending repeated requests immediately after receiving a `429` response.

## 500 Server Error

A `500` response indicates that the server encountered an unexpected error while processing the request.

Try:

1. Retry the request after a short delay.
2. Verify that the request itself is valid.
3. Check whether the issue continues.
4. Save the `request_id` from the response.

If the problem persists, provide the request ID when contacting RSFlowHub support.

## 503 Service Unavailable

A `503 Service Unavailable` response indicates that the service is temporarily unavailable.

Wait briefly and retry the request.

For automated systems, use exponential backoff rather than continuously retrying.

## Request ID

RSFlowHub responses may include a `request_id`.

Example:

    {
      "success": true,
      "request_id": "req_example_123"
    }

Keep the request ID when investigating an API problem.

When contacting support, include:

- Request ID
- API endpoint
- HTTP status code
- Approximate request time
- Error message
- Relevant request parameters

Never send your API key when reporting an issue.

## Debugging Checklist

If an API request is failing, check the following in order:

1. Confirm the API endpoint.
2. Confirm the HTTP method.
3. Confirm the API key is valid.
4. Check the `Authorization` header.
5. Check the `Content-Type` header.
6. Validate the JSON request body.
7. Check required parameters.
8. Check your available credits.
9. Check the returned HTTP status code.
10. Save the request ID if one is returned.

## Example Request

A basic authenticated request should look like:

    curl -X POST "https://rsflowhub.com/api/v1/ai/chat" \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer YOUR_API_KEY" \
      -d '{
        "message": "Hello from RSFlowHub"
      }'

## Production Retry Strategy

For temporary failures such as `429`, `500`, and `503`:

- Do not retry immediately in a tight loop.
- Use exponential backoff.
- Add jitter to avoid synchronized retries.
- Set a maximum number of retries.
- Log the request ID when available.

## Security

When troubleshooting:

- Never share your API key.
- Never publish sensitive request data.
- Remove secrets from logs.
- Do not include credentials in GitHub issues.
- Rotate an API key if it has been exposed.

## Need More Help?

If you continue to experience an issue after checking this guide, contact RSFlowHub support.

When reporting an issue, include the request ID and relevant error information so the problem can be investigated more efficiently.