# AI-Powered Product Research & Competitive Intelligence Automation

An AI-powered automation project developed as part of the **Wayfair Externship**, focused on streamlining product research, competitor analysis, and market trend identification in the rug and outdoor rug category.

The project uses **n8n workflow automation, Google Gemini, web scraping, and JavaScript** to collect product information, transform unstructured data into structured insights, and support faster competitive product research.

## Project Overview

Product research often involves manually browsing multiple e-commerce platforms, collecting product specifications, comparing prices, and identifying market trends.

This project explores how AI and workflow automation can simplify that process by bringing product research, data extraction, and AI-powered analysis into one automated workflow.

## Objectives

- Automate product research across e-commerce sources.
- Extract relevant product specifications and pricing information.
- Clean and standardize product data.
- Use LLMs to generate meaningful product insights.
- Compare similar products across competing marketplaces.
- Identify pricing patterns and product trends.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI-powered product analysis and insights |
| JavaScript | Data cleaning and transformation |
| Cheerio | HTML parsing and web scraping |
| HTTP Request | API and web data retrieval |
| JSON | Structured data exchange |
| Docker Desktop | Local n8n environment |

## Workflow Architecture

1. **Input & Prompt Engineering** – Define product categories, research requirements, and extraction instructions.
2. **Web Scraping** – Collect product information and competitor links.
3. **Data Extraction** – Extract relevant product attributes from available product pages.
4. **Data Cleaning & Transformation** – Standardize product specifications and structure the information.
5. **AI-Powered Analysis** – Use Google Gemini to generate product insights and identify patterns.
6. **Competitive Analysis** – Compare similar products across marketplaces.
7. **Trend Insights** – Organize findings to support product research and decision-making.

## Product Attributes Analyzed

The project focuses on rug and outdoor rug product attributes, including:

- Product category
- Size and dimensions
- Material
- Construction
- Pile height
- Backing material
- Washability
- Indoor/outdoor suitability
- Current price
- Price per square foot

## Key Learning Outcomes

Through this externship, I gained practical exposure to:

- Designing and executing automated workflows using n8n.
- Integrating LLMs into automation pipelines.
- Writing effective prompts for structured AI outputs.
- Extracting and processing web-based product information.
- Working with APIs, JSON, and JavaScript.
- Applying AI to real-world product research and competitive analysis.
- Understanding how AI agents and automation can reduce repetitive research tasks.

## Project Architecture

**Input → Data Collection → Data Extraction → Data Transformation → AI Analysis → Competitive Insights**

## Running the Project

The workflow was developed using n8n in a local Docker Desktop environment.

To explore the project:

1. Install Docker Desktop.
2. Set up an n8n instance.
3. Import the exported n8n workflow JSON file, if included in this repository.
4. Configure the required API credentials.
5. Execute the workflow and review the output.

**Note:** API credentials and environment variables should be configured separately. Never commit API keys or sensitive credentials to GitHub.

## What broke first: 
When I got to the multi-agent stages of my n8n workflow, nodes started failing with 429 "rate_limited" errors from Mistral's free tier. AI Agent nodes call the model several times in a row, so they quickly used up the free quota, and some agents ran while others didn't. To fix it, I added longer Wait nodes and Retry On Fail settings, pinned the outputs of nodes that already worked so tests stopped wasting quota, and trimmed oversized inputs. I also matched each model to the task: Google Gemini or OpenRouter for the agents doing complex analysis, and lighter models for simple steps, which kept the whole pipeline running within free limits.

## Future Enhancements

- Expand product research to additional e-commerce marketplaces.
- Improve product matching using attribute-based similarity.
- Add automated price comparison and historical price tracking.
- Build an interactive product research dashboard.
- Introduce advanced AI agents for product recommendations.
- Add workflow error handling, validation, and scheduled execution.

## Acknowledgment

Developed as part of the **Wayfair Externship**, exploring practical applications of AI, workflow automation, and data-driven product research.

---

*This project represents my learning journey in AI automation, LLM integration, and intelligent workflow development.*
