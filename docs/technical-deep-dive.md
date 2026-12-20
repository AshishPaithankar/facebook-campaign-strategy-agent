# Technical Deep Dive – AI-Powered Facebook Campaign Strategy Agent

## 1. Introduction

The Facebook Campaign Strategy Agent is a workflow automation solution developed using Make.com. It combines external market research, generative AI, conditional image-generation workflows and Google Workspace integrations to automate key stages of Facebook campaign planning.

The system is designed to transform product and campaign information into structured marketing recommendations and supporting advertising assets.

## 2. Input Layer – Custom Webhook

The workflow begins with a Make.com Custom Webhook that receives campaign-related information.

The configured input fields include:

| Input | Description |
|---|---|
| brand_name | Brand or organization name |
| product | Product or service being promoted |
| description | Product description |
| country | Target country |
| city/state | Target geographical region |
| language | Language for campaign content |
| landing_url | Product or campaign landing page |
| price | Product price |
| date | Campaign or event date |
| cta_text | Desired call to action |
| organization_image_URL | Brand or organization image |
| product_image_url | Optional product image |

These inputs are subsequently mapped into market research requests, Gemini prompts, image-generation prompts and campaign storage modules.

## 3. Market Research Layer – SerpApi

The workflow uses HTTP modules to retrieve external market information through SerpApi.

Three research requests are configured:

### 3.1 Competitor Pricing Research

Uses the Google Search engine with a query based on the product and target location.

The query searches for pricing, plans and offers to identify relevant competitor information.

### 3.2 Industry News Research

Uses the Google News engine to retrieve news related to the product and marketing campaigns in the target region.

### 3.3 General Market Research

Uses another Google Search request to collect broader product and market insights.

### Research Configuration

The requests use the following dynamic parameters:

- `q`: Search query constructed from product and location inputs.
- `hl`: Language parameter.
- `gl`: Country parameter.
- `num`: Configured number of search results.

The HTTP modules request parsed JSON responses.

## 4. Research Aggregation – JSON

A JSON creation module combines the research responses into a structured `market_research` object.

The object contains three main collections:

- `recent_news`
- `pricing_web_results`
- `general_web_insights`

The collections retain relevant titles, headlines, snippets, source information and URLs from the retrieved results.

This consolidated research object is passed to the campaign strategy generation module.

## 5. AI Campaign Strategy Generation – Gemini 2.5 Flash

The workflow uses Google Gemini 2.5 Flash to generate a comprehensive Facebook marketing strategy.

The model receives:

1. Product and brand information.
2. Campaign and geographical information.
3. Pricing and landing-page information.
4. Aggregated market research data.

### Prompt Engineering

The configured prompt instructs Gemini to analyze competitor activity, industry trends, market positioning and pricing information.

It requests a structured JSON response containing the following sections:

**Strategy Overview**
- Executive summary
- Key insights
- Competitive landscape

**Target Audience**
- Primary audience segments
- Interests
- Demographics
- Audience exclusions

**Messaging Strategy**
- Primary hook
- Supporting hooks
- Value propositions
- Competitive positioning
- Tone

**Advertising Format**
- Recommended Facebook ad format
- Reasoning
- Visual style
- Key visual elements

**Post Caption**
- Campaign caption in the requested language
- Product messaging
- CTA
- Relevant hashtags
- Location and campaign date when supplied

**Pricing Recommendation**
- Suggested price range
- Competitive analysis
- Pricing tiers found
- Positioning strategy
- Pricing reasoning
- Optimization suggestions
- Comparison with the user's supplied price

**Success Metrics and Recommendations**
- Campaign metrics to monitor
- Research-based marketing recommendations

### Structured Output

The Gemini generation module is configured with JSON as its response MIME type.

A downstream JSON parsing module converts the generated response into structured fields for subsequent workflow operations.

## 6. Campaign Data Storage – Google Sheets

The workflow uses Google Sheets to store campaign information and generated strategy fields.

The configured data mapping includes:

- Product and brand information
- Product description
- CTA and language
- Target location
- Strategy summary and key insights
- Target audience
- Messaging hook
- Recommended advertising format
- Post caption
- Pricing recommendation
- Success metrics
- Research recommendations
- Competitor insights
- Landing page
- Campaign date
- Job identifier and execution timestamp

The workflow initially creates a campaign row and later updates it with generated asset information.

## 7. Conditional Image Generation

A Make.com router separates the image-generation workflow into two paths based on whether a product image URL is available.

### Path A: Without Product Image

When a product image is not available:

1. The organization logo is uploaded to Gemini.
2. Gemini receives the campaign strategy and brand image.
3. The prompt asks Gemini to create a detailed, model-agnostic Facebook advertising image prompt.
4. The prompt considers brand colors, messaging, visual style, target audience, ad format and CTA.
5. The generated prompt is passed into the image-generation request.

This path uses conceptual or industry-relevant imagery instead of an actual product photograph.

### Path B: With Product Image

When a product image is available:

1. The workflow retrieves the product image.
2. The image and brand assets are uploaded to Gemini.
3. Gemini receives the campaign strategy and visual context.
4. It generates an image-generation prompt that incorporates the supplied product image and brand identity.
5. The resulting prompt is passed into the image-generation request.

### Image Prompt Engineering

The configured prompts consider:

- Recommended Facebook ad format
- Visual style
- Key visual elements
- Primary campaign hook
- Brand colors
- Product messaging
- CTA
- Target language
- Campaign location and date
- Visual hierarchy and composition

The prompts also specify format-dependent image dimensions for Feed, Stories, Reels and Carousel creatives.

## 8. AI Image Generation – Replicate API

The generated image prompt is structured into a JSON request containing the prompt, output format and organization image URL.

The workflow then integrates with the Replicate API for image generation.

The generated image is subsequently retrieved through an HTTP file retrieval module.

Google Drive upload modules store the generated assets, and Google Sheets is updated with the generated image URL.

## 9. Google Workspace Integration

The workflow integrates multiple Google Workspace services:

| Service | Configured responsibility |
|---|---|
| Google Sheets | Store campaign information and generated strategy fields |
| Google Drive | Store brand assets and generated advertising images |
| Google Docs | Generate and store marketing reports |

These integrations provide a centralized way to organize campaign information and generated assets.

## 10. Final Response

The workflow includes a JSON creation stage to prepare the final structured response and a Make.com webhook response module to return the result to the calling application.

This allows the workflow to expose campaign-generation results through a webhook-based interface.

## 11. Technical Design Decisions

### Workflow Orchestration

Make.com provides visual workflow orchestration and allows multiple external services to be integrated without implementing a separate backend service for every operation.

### Research-Grounded Generation

Market research data is supplied to Gemini alongside product information. This provides external context for campaign recommendations rather than relying exclusively on the model's pre-trained knowledge.

### Conditional Image Processing

Separate image-generation paths allow the workflow to handle products with and without supplied product photographs.

### Structured JSON

JSON is used to organize research inputs, AI-generated strategy fields and downstream data mappings.

### Google Workspace Integration

Google Sheets, Drive and Docs provide storage and reporting capabilities without requiring a separate database implementation in this workflow.

## 12. Limitations and Potential Improvements

The following are engineering considerations and potential improvements, not claims that these features were implemented.

### Research Quality
- Validate source credibility and publication dates.
- Improve competitor identification and duplicate-result handling.
- Preserve source-level evidence for pricing recommendations.

### AI Output Reliability
- Validate generated JSON against a formal schema.
- Add handling for malformed or incomplete model responses.
- Distinguish observed competitor prices from AI-generated estimates.

### Workflow Reliability
- Introduce explicit error-handling and retry strategies.
- Add logging and execution monitoring.
- Handle API rate limits and unavailable external services.
- Track campaign execution status consistently.

### Image Generation
- Validate generated image dimensions and output formats.
- Add image-quality checks.
- Review generated advertising content before publication.

### Security
- Store credentials in secure Make.com connections.
- Avoid committing API tokens and private identifiers.
- Apply appropriate access controls to stored campaign assets.

## 13. Conclusion

The project demonstrates how workflow automation, market research retrieval, prompt engineering, generative AI, conditional processing and external API integrations can be combined to support Facebook marketing campaign development.

It provides a practical example of applying AI to a business workflow involving research, strategy generation, creative asset preparation and structured reporting.

---

**Author:** Ashish Paithankar

**Project:** AI-Powered Facebook Campaign Strategy Agent

**Platform:** Make.com
