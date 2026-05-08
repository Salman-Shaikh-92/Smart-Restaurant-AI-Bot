# 🤖 Enterprise-Grade AI WhatsApp Restaurant Agent

An intelligent, fully automated conversational agent built for modern hospitality businesses. This system orchestrates **n8n, Google Gemini (GenAI), Twilio, and Google Sheets** to handle the entire customer lifecycle—from initial greeting to order placement and automated post-delivery engagement.

## ✨ Core Engineering Highlights

* **🚦 Agentic Intent Routing:** Implemented a "Traffic Police" LLM logic that classifies incoming messages (Greetings, Orders, Bookings, or Inquiries) and routes them to specific sub-flows with high precision.
* **🧠 Context-Aware AI Manager:** Powered by **Google Gemini 1.5 Flash**, the agent manages complex multi-turn conversations, maintaining context to handle item quantities, dish customizations, and user details.
* **🧾 Dynamic Order & Bill Generation:** Automatically generates unique Order IDs (ORD-XXXX) and 4-digit secure verification codes. It produces a formatted E-Bill directly within WhatsApp.
* **📊 Real-Time CRUD Operations:** * **Live Menu:** Fetches real-time pricing and availability from Google Sheets.
    * **Order Logging:** Records confirmed orders instantly into a centralized database.
    * **Feedback Sync:** Updates existing order records with customer ratings.
* **🔄 Closed-Loop Automation:** An autonomous polling workflow monitors order status changes and triggers personalized WhatsApp feedback requests once an order is marked as 'Delivered'.

## 🛠️ Technical Stack

* **Logic Engine:** n8n (Workflow Automation)
* **Large Language Model:** Google Gemini 1.5 Flash
* **Communication API:** Twilio (WhatsApp Business API)
* **Database/CMS:** Google Sheets API
* **Memory:** LangChain Buffer Window Memory for persistent session state.

## 📂 Repository Structure

* `AI_Restaurant_Chatbot_Workflow.json`: The primary engine for NLP, routing, and order management.
* `Automated_Customer_Feedback_Loop.json`: The background worker for post-purchase engagement.

## 🚀 Impact & Business Value

* **24/7 Availability:** Zero downtime in responding to customer queries.
* **Reduced Overhead:** Automates 90% of manual order entry and inquiry handling.
* **Enhanced CX:** Instant billing and professional automated feedback loops increase customer trust.

## 🔧 Setup & Deployment

1.  **Import:** Upload the provided `.json` files into your n8n environment.
2.  **Credentials:** Configure Twilio, Google Sheets (OAuth2), and Google Gemini API keys.
3.  **Sheet Config:** Ensure your Google Sheet has headers for `Order_ID`, `Customer_Name`, `Order_Details`, `Total_Bill`, and `Order_Status`.
4.  **Webhooks:** Update your Twilio Sandbox/Production webhook URL to your n8n production endpoint.

---
*Developed by Shaikh Mohammed Salman*
