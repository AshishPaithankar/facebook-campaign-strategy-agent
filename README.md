# AI-Powered Facebook Campaign Strategy Agent

An AI-powered marketing automation system that combines real-time market research, generative AI, and image generation to automate Facebook campaign strategy development.

Developed as part of an AI research project at **IIT Bombay**, this project demonstrates how AI and workflow automation can streamline marketing research, campaign planning, content generation, and asset creation.

## Project Overview

The system accepts product and campaign information through a Make.com webhook, retrieves relevant market research using external APIs, and leverages Google Gemini to generate structured Facebook marketing strategies.

It also includes conditional image-generation workflows that use brand and product assets to create advertising visuals. The generated campaign information and assets are integrated with Google Workspace services for storage and reporting.

## Project Objectives

- Automate pre-campaign market research.
- Retrieve competitor pricing and relevant market insights.
- Generate AI-assisted Facebook marketing strategies.
- Identify target audiences and suitable advertising formats.
- Generate campaign captions and messaging recommendations.
- Create advertising visuals using AI image generation.
- Organize campaign information and generated reports.

## System Architecture

The solution is implemented using Make.com as the workflow orchestration platform, integrating market research APIs, generative AI models, image generation services, and Google Workspace applications.

## Technical Documentation

Explore the implementation details and system design:

- [System Architecture](docs/architecture.md) – High-level workflow architecture, integrations and data flow.
- [Technical Deep Dive](docs/technical-deep-dive.md) – Detailed explanation of webhook inputs, market research, Gemini strategy generation, conditional image generation and Google Workspace integration.
- [Make.com Workflow Export](facebook_campaign_workflow.json) – Sanitized workflow configuration for technical reference.

### High-Level Workflow

1. **Input Collection:** Receives product, brand, pricing, location, language, campaign and image information through a custom webhook.
2. **Market Research:** Uses SerpApi to retrieve Google Search results related to competitor pricing and general market insights, along with Google News results.
3. **Research Aggregation:** Combines the retrieved information into a structured JSON object.
4. **AI Strategy Generation:** Uses Google Gemini 2.5 Flash to generate campaign strategies based on product information and market research.
5. **Conditional Image Generation:** Follows different processing paths depending on whether a product image is provided.
6. **Asset Generation and Storage:** Uses Gemini and Replicate for image-generation processing and Google Drive for storing generated assets.
7. **Campaign Reporting:** Integrates Google Sheets and Google Docs for campaign data storage and report generation.
8. **Final Response:** Prepares and returns structured JSON through the webhook response module.

**Detailed Architecture:** [View System Architecture](docs/architecture.md)

## Technologies Used

| Technology | Purpose |
|---|---|
| Make.com | Workflow automation and orchestration |
| Google Gemini 2.5 Flash | AI-powered campaign strategy generation |
| SerpApi | Google Search and Google News retrieval |
| Replicate API | AI image generation |
| Google Sheets | Campaign information storage |
| Google Drive | Asset storage |
| Google Docs | Marketing report generation |
| HTTP / REST APIs | External service integration |
| JSON | Structured data exchange |
| Prompt Engineering | Guiding AI-generated campaign recommendations |

## Key Features

### 1. Automated Market Research
Retrieves product-related search results, competitor pricing information, and relevant industry news to provide market context for campaign planning.

### 2. AI-Powered Campaign Strategy
Uses Gemini 2.5 Flash to generate structured recommendations covering:

- Campaign strategy overview
- Target audience segmentation
- Audience interests and demographics
- Messaging and value propositions
- Facebook advertising format recommendations
- Campaign captions and calls to action
- Competitor pricing analysis
- Pricing recommendations
- Campaign success metrics
- Research-based recommendations

### 3. Conditional AI Image Generation
Supports two image-generation paths:

- **Without a product image:** Uses available brand assets and generated prompts to create conceptual advertising visuals.
- **With a product image:** Incorporates the supplied product image and brand assets into the image-generation workflow.

Both paths integrate with the Replicate API for image generation.

### 4. Campaign Data and Reporting
Integrates Google Workspace services to store campaign information, manage generated assets, and prepare marketing reports.

## Repository Structure

```text
facebook-campaign-strategy-agent/
│
├── README.md
│
├── facebook_campaign_workflow.json
│
└── docs/
    ├── README.md
    └── architecture.md
```

## Setup and Usage

The project is based on a Make.com scenario with external API integrations.

To reproduce the workflow:

1. Import the exported Make.com scenario into Make.com.
2. Configure the required API connections and credentials securely.
3. Configure the webhook and required input fields.
4. Verify the Google Workspace integrations and resource permissions.
5. Activate the scenario.
6. Submit product and campaign information through the configured webhook.
7. Review the generated campaign strategy, assets, and reports.

**Note:** The exported workflow is provided for architectural reference and reproduction. API credentials and private connection details are not included. Users must configure their own integrations and credentials before execution.

## Limitations and Considerations

- The quality of market research depends on the availability and relevance of external search results.
- AI-generated recommendations should be reviewed before being used in actual advertising campaigns.
- Competitor pricing and market recommendations may require independent verification.
- Generated campaign metrics are recommendations, not guaranteed performance outcomes.
- Successful execution depends on valid API credentials, service availability, and correctly configured integrations.

## Future Improvements

- Implement stronger validation of AI-generated JSON responses.
- Improve source attribution and verification for competitor pricing.
- Add automated error handling and retry mechanisms.
- Introduce campaign performance tracking and feedback-based optimization.
- Improve monitoring and logging across workflow modules.

## Author

**Ashish Paithankar**

MSc Statistics and Data Science | AI & Generative AI

[GitHub Profile](https://github.com/AshishPaithankar)

---

*This project demonstrates the practical application of generative AI, prompt engineering, market research retrieval, API integration, conditional automation, and AI-powered content generation in marketing strategy development.*
