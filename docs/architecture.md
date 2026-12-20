# System Architecture

## Overview

The Facebook Campaign Strategy Agent is an automated marketing workflow built using Make.com. It combines external market research, generative AI, image generation and Google Workspace integrations to produce structured campaign strategies and marketing assets.

## Architecture Diagram

```mermaid
flowchart TD
    A["Custom Webhook<br/>Product and campaign inputs"]

    B1["HTTP: Google Search<br/>Competitor pricing"]
    B2["HTTP: Google News<br/>Industry news"]
    B3["HTTP: Google Search<br/>General market insights"]

    C["JSON Create<br/>Aggregate market research"]
    D["Gemini 2.5 Flash<br/>Generate campaign strategy"]
    E["JSON Parse<br/>Parse structured strategy"]

    F["Google Sheets<br/>Add campaign record"]
    G["Google Drive<br/>Upload generated assets"]
    H["Google Sheets<br/>Update campaign record"]

    I{"Product image<br/>provided?"}

    J1["Upload organization logo"]
    J2["Gemini<br/>Create conceptual image prompt"]

    K1["Google Drive<br/>Retrieve product image"]
    K2["Gemini<br/>Upload image assets"]
    K3["Gemini<br/>Create image prompt"]

    L1["JSON Create<br/>Prepare image generation request"]
    L2["Replicate API<br/>Generate advertising image"]
    L3["HTTP Get File<br/>Retrieve generated image"]

    M["Google Drive<br/>Store generated image"]
    N["Gemini<br/>Generate marketing report"]
    O["Google Docs<br/>Create marketing report"]
    P["JSON Create<br/>Prepare final response"]
    Q["Webhook Response<br/>Return structured JSON"]

    A --> B1
    A --> B2
    A --> B3

    B1 --> C
    B2 --> C
    B3 --> C

    C --> D --> E --> F
    F --> I

    I -->|No product image| J1 --> J2
    I -->|Product image available| K1 --> K2 --> K3

    J2 --> L1
    K3 --> L1

    L1 --> L2 --> L3 --> M
    M --> H
    H --> N --> O --> P --> Q
```

## Workflow Stages

### 1. Input Collection

A Make.com Custom Webhook receives product and campaign information, including brand, product description, target location, language, pricing, landing page, CTA and available image inputs.

### 2. Market Research

Three HTTP requests use SerpApi to retrieve:

- Google Search results related to product pricing, plans and offers.
- Google News results related to the product and marketing campaigns.
- General Google Search results for market insights.

### 3. Research Aggregation and Strategy Generation

A JSON creation module combines the research results into a structured market research object.

Gemini 2.5 Flash receives the product information and aggregated research context. It is instructed to generate a structured Facebook campaign strategy covering audience segmentation, messaging, ad formats, captions, pricing recommendations and success metrics.

The generated JSON is parsed for downstream processing.

### 4. Conditional Image Generation

The workflow contains two image-generation routes:

- **Without product image:** Uses the organization logo and campaign strategy to generate a conceptual advertising image prompt.
- **With product image:** Retrieves and uploads the supplied product and brand assets before generating an image prompt.

Both routes use a Gemini-generated prompt and send a request to the Replicate image-generation API.

### 5. Output Processing and Storage

The generated image is retrieved and uploaded to Google Drive. The workflow updates the campaign record in Google Sheets and generates a marketing report using Gemini, which is saved in Google Docs.

### 6. Final Response

A JSON creation module prepares the final response, which is returned through the Make.com webhook response module.

## Technology Stack

| Component | Technology |
|---|---|
| Workflow orchestration | Make.com |
| Market research | SerpApi |
| Generative AI | Google Gemini 2.5 Flash |
| Image generation | Replicate API |
| Data formatting | JSON |
| Campaign storage | Google Sheets |
| File storage | Google Drive |
| Report generation | Google Docs |
| API integration | HTTP / REST |

## Notes

This diagram represents the configured workflow structure from the exported Make.com scenario. It does not imply that the current scenario is active or that every integration has been recently tested.

API credentials and private connection details are intentionally excluded from this public documentation.
