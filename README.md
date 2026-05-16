# 🚀 Lead Capture + AI Smart Response & Lead Categorization (n8n)

## 📌 Overview

This workflow automates lead handling using AI.
When a user submits a Google Form, the system generates a personalized email response and categorizes the lead automatically.

---

## ⚙️ Features

* Capture leads from Google Form
* AI-generated personalized email responses
* Automatic lead classification (Hot / Warm / Cold)
* Dynamic email sending via Gmail
* Google Sheets auto-update with lead category
* Clean and structured data processing

---

## 🔄 Workflow Architecture

Google Form → Google Sheets → n8n
→ AI Agent (OpenAI)
→ Parse Output (Code Node)
→ Gmail (Send Email)
→ Google Sheets (Update Category)

---

## 🧠 AI Logic

The AI analyzes:

* Service requirement
* Budget
* Timeline
* Project details

Based on these inputs, it:

1. Generates a human-like response
2. Classifies the lead:

   * Hot → High budget + urgent
   * Warm → Medium interest
   * Cold → Low intent

---

## 🧰 Tech Stack

* n8n (Automation)
* OpenAI API (AI processing)
* Google Forms & Sheets
* Gmail API

---

## 📂 Files

* `lead-capture-ai-response.json` → Workflow export file

---

## 🧪 How to Use

1. Import the JSON file into n8n
2. Connect credentials:

   * Google Sheets
   * Gmail
   * OpenAI API
3. Ensure sheet column names match exactly
4. Activate workflow
5. Submit test form

---

## ⚠️ Important Notes

* Email must be unique (used for row matching)
* AI output is parsed using Code Node (JSON.parse)
* Column names must match exactly:
  Name, Email, Budget, Timeline, etc.

---

## 📈 Use Cases

* Lead generation systems
* Coaching businesses
* Agencies & freelancers
* AI-based customer engagement

---

## 🔐 Security

* Use OAuth for Google services
* Keep OpenAI API key secure
* Do not expose credentials publicly

---

## 🎯 Outcome

This system reduces manual work by:

* Instantly responding to leads
* Prioritizing potential customers
* Maintaining structured lead data

---

## 🚀 Future Improvements

* Priority tagging (High/Medium/Low)
* Telegram/WhatsApp alerts
* CRM integration
* Lead scoring dashboard

---
