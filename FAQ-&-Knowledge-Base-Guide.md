# FAQ & Knowledge Base Guide

RSFlowHub provides APIs for building FAQ-based customer support, semantic FAQ matching, and knowledge-base powered search and Q&A.

There are two main approaches:

- FAQ Collections + FAQ Matcher
- Knowledge Bases + Vector Search / Q&A

## FAQ Matcher Flow

The FAQ Matcher workflow is designed for applications that already have a structured list of frequently asked questions and answers.

The typical flow is:

1. Create an FAQ Collection
2. Add FAQ questions and answers
3. Receive a `collection_id`
4. Send a customer query to the FAQ Matcher API
5. Receive the most relevant FAQ answer and confidence score

## Step 1 — Create an FAQ Collection

Use the FAQ Collections API:

    POST https://rsflowhub.com/api/v1/ai/faq-collections

Example request:

    {
      "name": "Customer Support FAQs",
      "faqs": [
        {
          "id": "faq_1",
          "question": "How do I reset my password?",
          "answer": "Go to Account Settings > Security and click on Change Password."
        },
        {
          "id": "faq_2",
          "question": "What is your refund policy?",
          "answer": "We offer a 14-day refund window for all subscription plans."
        }
      ]
    }

The API returns a collection ID that can be used for FAQ matching.

Example response:

    {
      "success": true,
      "data": {
        "collection": {
          "id": 12,
          "name": "Customer Support FAQs",
          "items_count": 2
        }
      },
      "meta": {
        "version": "v1"
      }
    }

## Step 2 — Match a Customer Query

Use the FAQ Matcher API:

    POST https://rsflowhub.com/api/v1/ai/faq-match

Example request:

    {
      "collection_id": 12,
      "query": "how to update my passcode?",
      "min_confidence": 0.4,
      "top_n": 1
    }

Example cURL:

    curl -X POST https://rsflowhub.com/api/v1/ai/faq-match \
      -H "Authorization: Bearer YOUR_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "collection_id": 12,
        "query": "how to update my passcode?",
        "min_confidence": 0.4,
        "top_n": 1
      }'

## FAQ Matcher Response

A successful response contains the matched FAQ, confidence score, and match reason.

Example:

    {
      "success": true,
      "data": {
        "result": {
          "matches": [
            {
              "id": "faq_1",
              "question": "How do I reset my password?",
              "answer": "Go to Account Settings > Security and click on Change Password.",
              "confidence": 0.9562,
              "match_reason": "Semantic similarity match."
            }
          ]
        }
      },
      "meta": {
        "credits_used": 2,
        "credits_remaining": 998
      }
    }

## FAQ Matcher Options

### `collection_id`

The ID of the FAQ collection to search.

Required.

### `query`

The customer question or search query.

Required.

Maximum length: 5,000 characters.

### `min_confidence`

Optional confidence threshold from `0.0` to `1.0`.

Default: `0.3`.

Use this when you want to filter out weak matches.

### `top_n`

Optional number of matches to return.

Allowed range: `1` to `5`.

Default: `1`.

## Multilingual FAQ Matching

The FAQ Matcher can handle multilingual and cross-language queries.

This allows applications to match customer questions even when the language or wording differs from the stored FAQ content.

## Knowledge Bases

For larger or more flexible knowledge sources, RSFlowHub provides the Knowledge Bases & Search API.

Knowledge Bases can be used with:

- FAQs
- Plain text content
- PDF documents
- Vector search
- Grounded AI Q&A

## Knowledge Base Integration Flow

The typical Knowledge Base workflow is:

1. Create a Knowledge Base
2. Add knowledge items or FAQs
3. Upload documents such as PDF or TXT
4. Perform vector search
5. Ask grounded questions against the knowledge base

Main endpoint:

    POST https://rsflowhub.com/api/v1/knowledge-bases

Example Knowledge Base:

    {
      "name": "Support KB",
      "description": "Customer support documentation",
      "status": "active"
    }

## Grounded Knowledge Q&A

After adding content to a Knowledge Base, applications can ask questions using:

    POST https://rsflowhub.com/api/v1/knowledge-bases/{id}/ask

Example:

    {
      "question": "What is the refund policy for annual subscriptions?",
      "top_k": 3,
      "min_confidence": 0.3
    }

Example cURL:

    curl -X POST https://rsflowhub.com/api/v1/knowledge-bases/1/ask \
      -H "Authorization: Bearer YOUR_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "question": "What is the refund policy for annual subscriptions?"
      }'

Example response:

    {
      "success": true,
      "data": {
        "answer": "Annual subscriptions are eligible for a full refund within 14 days of purchase.",
        "sources": [
          {
            "id": "12",
            "source_type": "faq",
            "title": "Refund Policy",
            "confidence": 0.94
          }
        ],
        "usage": {
          "credits_used": 3,
          "credits_remaining": 997
        }
      }
    }

## Which Approach Should You Use?

### Use FAQ Collections + FAQ Matcher when:

- You have a structured FAQ list
- You want direct FAQ-to-query matching
- You need confidence scores
- You want a simple FAQ support system

### Use Knowledge Bases when:

- You have larger documentation
- You need PDF or text document indexing
- You need vector search
- You want grounded AI answers with source information
- You are building a documentation or support assistant

## Common Errors

### 400 Bad Request

Check the JSON syntax and required request fields.

### 401 Unauthorized

Check your API key and authentication header.

### 402 Insufficient Credits

Check your available RSFlowHub credits.

### 422 Validation Error

Check the request parameters, data types, and allowed values.

### 429 Rate Limit

Respect the `Retry-After` response header and retry using exponential backoff.

## Production Recommendations

For production applications:

- Keep your API key private.
- Use a client timeout of approximately 5 to 8 seconds.
- Implement retry handling for temporary `429` and `5xx` responses.
- Use exponential backoff with jitter.
- Monitor confidence scores for FAQ matching.
- Keep knowledge-base content updated.

## Official Documentation

FAQ Collections API:

https://rsflowhub.com/docs/api/faq-collections

FAQ Matcher API:

https://rsflowhub.com/docs/api/faq-match

Knowledge Bases & Search API:

https://rsflowhub.com/docs/api/knowledge-bases

## Next Steps

After integrating FAQ or Knowledge Base APIs, explore the RSFlowHub examples repository for implementation examples and the API documentation for detailed endpoint specifications.