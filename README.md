# AI in Healthcare: Automated News Briefing Workflow

An automated **n8n** workflow that collects daily global and India-specific news on Artificial Intelligence in healthcare, synthesizes the developments using **Gemini 3.1 Flash-Lite**, converts the output into a formatted A4 PDF report, and delivers it via email.

---

## Overview

Staying updated on fast-moving developments in AI and healthcare is time-consuming, while relying solely on standalone LLM queries introduces knowledge-cutoff gaps and potential hallucinations on recent news. 

This workflow solves that problem using a Retrieval-Augmented Generation (RAG)-style pipeline: it pulls live articles from verified news feeds, grounds the LLM strictly on those retrieved articles, and automates formatting and email delivery.

---

## Architecture & Workflow Pipeline

```text
[Schedule Trigger (05:00)] ──┬──► [Global AI Healthcare RSS] ──┐
                              └──► [India AI Healthcare RSS]  ──┴──► [Merge & Aggregate]
                                                                            │
[Email PDF Report] ◄── [Download PDF] ◄── [PDFco HTML-to-PDF] ◄── [Gemini 3.1 Flash-Lite]
```

### Node Breakdown

1. **Schedule Trigger / Manual Trigger:** Runs automatically every day at `05:00` (with a manual trigger available for on-demand execution).
2. **Global & Local RSS Feed Readers:** Queries Google News RSS for `"AI in healthcare"` and `"artificial intelligence healthcare"` across both **US/Global** (`en-US`) and **India** (`en-IN`) editions over a 7-day rolling window.
3. **Combine News & Collect Articles:** Merges both feeds and aggregates up to 40 articles, extracting `title`, `link`, and `pubDate` into a clean JSON payload.
4. **Message a Model (Gemini 3.1 Flash-Lite):** Processes the aggregated articles with low temperature (`0.4`) and strict grounding instructions to output self-contained, print-ready HTML containing:
   - Executive Summary (3–5 bullet points)
   - Global Developments (with source links)
   - Local (India) Developments (with source links)
   - Key Industry Trends
5. **Create PDF & Download PDF (PDFco):** Converts the generated HTML document into an A4-sized PDF (`AI-in-Healthcare-Update.pdf`) and downloads the binary file.
6. **Email PDF Report (Gmail):** Sends the compiled PDF briefing automatically to the target recipient(s).

---

## Tech Stack

- **Orchestration:** n8n
- **Data Ingestion:** Google News RSS Feeds
- **LLM / Synthesis:** Google Gemini (`gemini-3.1-flash-lite`)
- **Document Generation:** PDFco API (HTML to PDF)
- **Delivery:** Gmail API (OAuth2)

---

## Setup & Installation

### Prerequisites
- An active **n8n** instance (Cloud or Self-Hosted via Docker)
- **Google Gemini API** credentials
- **PDFco API** key
- **Gmail OAuth2** credentials

### Steps to Import
1. Download or copy the workflow JSON (`AI_in_Healthcare_update.json`).
2. Open your n8n dashboard and select **Workflows → Import from File** (or paste the JSON directly onto the canvas).
3. Configure credentials in the following nodes:
   - **Message a model:** Connect your Google Gemini / PaLM API credentials.
   - **Create PDF:** Connect your PDFco API key.
   - **Email PDF Report:** Connect your Gmail OAuth2 account and update the `sendTo` recipient address.
4. Click **Test Workflow** to verify PDF generation and email delivery.
5. Toggle the workflow status to **Active** to enable scheduled daily runs.

---

## Customization

- **Frequency & Time:** Adjust the hour or interval in the **Schedule Trigger** node (and update the `when:7d` RSS parameter or report title if switching between daily and weekly cadences).
- **Topic / Region:** Modify the query string in the RSS Feed nodes to track different domains, keywords, or regional editions.
- **Recipients:** Update the `sendTo` field in the **Email PDF Report** node to add multiple stakeholders or mailing lists.