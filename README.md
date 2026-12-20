# AI-Powered Facebook Campaign Strategy Agent

An AI-powered marketing automation project that generates structured Facebook campaign strategies using product information, AI-powered content generation, and real-time market research.

## Project Overview

Developed as part of an AI research project at IIT Bombay, this solution aims to automate parts of the pre-campaign research and Facebook marketing strategy creation process.

The workflow accepts product and campaign information, gathers relevant market insights, and uses Google's Gemini model to generate a structured campaign strategy.

## Objectives

- Automate pre-campaign market research.
- Gather relevant product pricing and market information.
- Generate AI-assisted Facebook campaign strategies.
- Reduce repetitive manual research and strategy preparation.
- Produce structured marketing recommendations from user inputs.

## Workflow Architecture

The automation is built using Make.com and integrates external APIs with a generative AI model.

**High-level workflow:**

1. **Input Collection:** Receives product and campaign details through a custom webhook.
2. **Market Research:** Uses SerpApi to retrieve Google search results and Google News information relevant to the product and target location.
3. **Research Aggregation:** Organizes the retrieved information into structured market research data.
4. **AI Strategy Generation:** Sends the product details and research context to Gemini 2.5 Flash.
5. **Structured Output:** Generates a JSON-formatted Facebook campaign strategy.

## Technologies Used

- Make.com – Workflow automation and API orchestration
- Google Gemini 2.5 Flash – Generative AI for campaign strategy creation
- SerpApi – Google Search and Google News data retrieval
- REST APIs – Integration between workflow components
- JSON – Structured input and output handling
- Prompt Engineering – Guiding the AI model to generate campaign recommendations

## Campaign Strategy Components

The workflow is designed to generate recommendations covering:

- Campaign strategy overview
- Target audience segmentation
- Audience interests and demographics
- Messaging and advertising recommendations
- Facebook ad format suggestions
- Campaign captions and calls to action
- Competitor and product pricing insights
- Campaign success metrics
- Research-based marketing recommendations

## Project Structure

```text
facebook-campaign-strategy-agent/
│
├── README.md
├── workflow/
│   └── facebook_campaign_workflow.json
│
├── docs/
│
├── screenshots/
│
└── examples/
```

## Setup and Usage

This project uses a Make.com scenario and external API integrations.

To reproduce the workflow:

1. Import the exported scenario into Make.com.
2. Configure the required API connections and credentials securely.
3. Configure the webhook and required input fields.
4. Activate the scenario.
5. Submit product and campaign information through the configured webhook.
6. Review the generated campaign strategy.

**Note:** API credentials are not included in this repository. Users must configure their own credentials before running the workflow.

## Important Notes

- AI-generated campaign strategies should be reviewed before being used in real advertising campaigns.
- Market research results depend on the availability and quality of external search data.
- Generated recommendations and projected metrics should not be treated as guaranteed campaign performance.

## Author

**Ashish Paithankar**

MSc Statistics and Data Science | AI & Generative AI

[GitHub Profile](https://github.com/AshishPaithankar)

---

*This project demonstrates the application of workflow automation, API integration, prompt engineering, market research retrieval, and generative AI in marketing strategy development.*
