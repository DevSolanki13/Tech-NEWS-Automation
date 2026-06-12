# 🚀 Tech News Research Agent

**Author:** Dev Solanki

## 📖 Overview
The **Tech News Research Agent** is a fully automated, scheduled workflow designed to reduce manual effort in discovering, analyzing, and distributing technology and science news. Built on **n8n**, this agent automatically aggregates RSS feeds from top technical and scientific sources, processes the data through an advanced AI model (Groq/LLaMA 3), and delivers highly condensed, highly readable summaries directly to a Discord channel every morning.

## ✨ Key Features
* **Automated Data Aggregation:** Pulls live XML data from highly specific tech and science feeds (e.g., NASA, MongoDB, Chromium).
* **AI-Powered Summarization:** Leverages the blistering speed of the Groq API (LLaMA-3.1-8B-Instant) to condense full articles into 1-2 sentence technical briefs.
* **Smart Filtering & Sorting:** Uses custom JavaScript logic to sort incoming articles chronologically and cap the payload to prevent AI context window overload.
* **Automated Distribution:** Pushes the final curated payload natively to Discord via Webhooks.
* **Zero-Touch Scheduling:** Runs autonomously on a scheduled cron-style trigger (8:00 AM daily).

## 🛠️ Tech Stack & Concepts
* **n8n:** Visual workflow orchestration and automation.
* **Groq API (LLaMA 3):** Ultra-fast Large Language Model for natural language processing and formatting.
* **Discord Webhooks:** For seamless delivery of the final reporting payload.
* **JavaScript:** For custom data manipulation, sorting, and array handling within n8n code nodes.
* **RSS/XML:** Standardized syndication protocols for reliable data ingestion.

## 🗺️ Workflow Architecture

The pipeline consists of a linear, highly optimized sequence of nodes:
1. **Schedule Trigger:** Initiates the workflow daily.
2. **List & Read RSS Feeds:** Ingests target URLs and parses the XML.
3. **Sort & Aggregate (Code Node):** Custom JS to parse, sort by date, and format into a single context string.
4. **AI Summarizer (Groq):** A LangChain-powered LLM node with strict system prompts for Markdown formatting.
5. **Discord Webhook:** Delivers the finalized brief.

![n8n Workflow Architecture](./n8n-workflow.png)

## 📡 Output Preview

The final output is a clean, minimalist, high-contrast dashboard delivered directly into Discord, utilizing URL angle brackets `< >` to strip bulky image previews for rapid, distraction-free scanning.

![Discord Output Preview](./discord-preview.png)

## 🚀 How to Run Locally

1. **Prerequisites:** * An active [n8n](https://n8n.io/) instance (Cloud or Self-Hosted).
   * A free [Groq API Key](https://console.groq.com/).
   * A Discord Server with permission to create a Webhook.
2. **Import Workflow:** * Open your n8n workspace, click **Add Workflow**, and select **Import from File** (or simply copy and paste the raw JSON provided in this repository directly onto the canvas).
3. **Configure Credentials:**
   * Open the **Groq Chat Model** node and input your API key.
   * Open the **Send to Discord Webhook** node and paste your specific Discord Webhook URL.
4. **Customize Feeds:**
   * Open the `List RSS Feeds` code node to easily swap out URLs to track any software, framework, or news source you prefer.
5. **Activate:** Toggle the workflow to **Active** in the top right corner.
