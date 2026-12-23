# AI-Powered Smart Lead and Feedback Triage System

An automated **n8n** workflow powered by **Google Gemini**, a **Structured Output Parser**, and **Airtable** that captures customer inquiries via a web form, classifies and structures the data using AI, and automatically logs records into a database.

![Workflow Architecture](workflow-preview.png.png)

## How It Works
1. **Form Trigger (`On form submission`):** Captures the user's name, email, and message via a hosted n8n web form.
2. **Basic LLM Chain + Google Gemini Chat Model:** Analyzes the submission to classify intent and extract structured details.
3. **Structured Output Parser:** Enforces a strict JSON schema so the AI output is clean, reliable, and free of extra text.
4. **Airtable (`Create a record`):** Automatically maps and saves the structured JSON fields into an Airtable base for tracking and follow-ups.

## Tech Stack
* **Orchestration:** n8n
* **AI Model:** Google Gemini API
* **Output Formatting:** Structured Output Parser (JSON Schema)
* **Database:** Airtable

## How to Use
1. Download `n8n-gemini-structured-data-extractor.json` from this repository.
2. Open your n8n instance and create a new workflow.
3. Click the **`...`** menu in the top-right corner and select **Import from File**.
4. Connect your **Google Gemini API** and **Airtable** credentials to the respective nodes.
5. Activate the workflow and test using the Form Trigger URL.
