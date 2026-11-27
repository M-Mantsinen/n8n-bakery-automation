# Bakery Order Automation (n8n)

An AI-powered workflow automation built with **n8n** for a fictional bakery to search and tailor a cake recipe according to customer orders automatically. *(Note: Built and tested in a local/sandbox environment using mock data).*

## How It Works
1. **Form Trigger:** Receives incoming mock customer order data.
2. **Basic LLM Chain 1:** Creates appropriate search terms according to customer's preferences.
3. **Web Scraping & Data Aggregation:** Splits the items (`Split Out`), fetches data from a predefined recipe website via `HTTP Request`, extracts relevant content using the `HTML` node, and merges the collected data back together (`Aggregate`).
4. **Basic LLM Chain 2:** Picks up the most suitable recipe and tailors it according to the customers order.
5. **Conditional Routing & Storage:** Evaluates whether the customer had reported any allergies with an `If` node and routes the processed data into one of two n8n **Data Tables** based on the decision.

## Tech Used
* **Platform:** n8n (Workflow Automation)
* **AI & Structuring:** Basic LLM Chains (OpenRouter), Structured Output Parser
* **Data Extraction & Storage:** Web Scraping (HTTP Request & HTML nodes), n8n Data Tables

## How to Use
1. Download the `.json` workflow file from this repository.
2. Open your n8n workspace and create a new workflow.
3. Click the top-right menu (`...`) -> **Import from file** and select the downloaded JSON file.
