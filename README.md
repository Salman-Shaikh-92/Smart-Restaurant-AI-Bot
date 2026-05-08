# 🤖 AI-Powered WhatsApp Restaurant Chatbot (n8n + Gemini + Twilio)

An intelligent, fully automated WhatsApp chatbot built for modern restaurants using **n8n, Google Gemini AI, Twilio, and Google Sheets**. This system handles everything from intent routing and order placement to live menu fetching and automated feedback collection.

## ✨ Core Features

* **🚦 Smart Intent Routing:** Uses a basic LLM chain to analyze incoming customer messages and route them to the correct flow (Greeting, Order Taking, Table Booking, or Info).
* **🛒 AI Order Management:** An AI Agent (powered by Gemini Flash-Lite) interacts with customers in a natural, conversational tone, takes orders, and generates a formatted E-Bill with a unique Order ID and Secret Verification Code.
* **📊 Real-Time Database (Google Sheets):** * Fetches the live menu directly from Google Sheets.
    * Appends new orders instantly to a centralized orders sheet.
    * Updates existing rows with customer feedback.
* **🔄 Automated Feedback Loop:** A separate background workflow polls the database. When an order status is marked as complete, it automatically triggers a WhatsApp message asking the customer for their rating/review.
* **🚫 Media Handling:** Automatically detects and handles unsupported media types (images, voice notes) by asking the user to type their request.

## 🛠️ Tech Stack
* **Workflow Automation:** n8n
* **AI/LLM:** Google Gemini (2.5 Flash-Lite)
* **Messaging API:** Twilio (WhatsApp Business API)
* **Database/Storage:** Google Sheets API

## 📂 Repository Structure
* `Main_AI_Chatbot_Workflow.json`: The primary workflow handling main conversational AI, routing, and order placement.
* `Feedback_Automation_Workflow.json`: The polling workflow that triggers post-delivery feedback requests.

## 🚀 Setup Instructions
1. Import the `.json` files into your n8n instance.
2. Configure your Credentials for Twilio, Google Sheets, and Google Gemini.
3. Update the Google Sheet IDs in the nodes to match your own menu and order sheets.
4. Set up your Twilio Webhook to point to the n8n production URL.
