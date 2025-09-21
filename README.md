# Futurescale Digital Technology FAQ Chatbot (n8n + Telegram)

This repository contains an **n8n workflow** for a Telegram-based FAQ Chatbot designed for **Futurescale Digital Technology**. The chatbot leverages **Google Gemini (PaLM)**, **Google Sheets**, and **SerpAPI** to provide accurate and contextual answers to user queries.

---

## 🚀 Features

* **Telegram Bot Integration** – Responds to user messages in real-time.
* **Multi-language Support** – Supports **Bahasa Indonesia** and **English**, with a `/lang` command for switching.
* **FAQ via Google Sheets** – Fetches data from Google Sheets to answer questions about Futurescale Digital Technology.
* **External Knowledge via SerpAPI** – Handles non-Futurescale questions using SerpAPI.
* **AI-Powered Responses** – Uses **Google Gemini (PaLM)** as the core language model for natural conversations.
* **Conversation Memory** – Maintains short-term memory per user session for better continuity.

---

## 📂 Project Structure

* `My workflow.json` → Main n8n workflow file.
* **Nodes used in workflow:**

  * `Telegram Trigger`
  * `AI Agent (LangChain)`
  * `Google Gemini Chat Model`
  * `Google Sheets (FAQ Storage)`
  * `SerpAPI`
  * `Simple Memory`
  * `Switch & If` nodes for language and command handling

---

## ⚙️ How It Works

1. **User sends a message on Telegram** → Triggered by `Telegram Trigger` node.
2. **Command Handling** → `/start` greets the user, `/lang` provides language selection.
3. **Language Selection** → User’s language preference is stored in Google Sheets.
4. **Message Processing** →

   * If question is about Futurescale → FAQ retrieved from Google Sheets.
   * If question is outside Futurescale → Answer fetched via SerpAPI.
5. **AI Response Generation** → Google Gemini generates a response with context + memory.
6. **Telegram Reply** → Bot sends back the answer to the user.

---

## 🔑 Requirements

Before importing and running the workflow, ensure you have:

* [n8n](https://n8n.io/) instance running
* A **Telegram Bot** (created via [BotFather](https://core.telegram.org/bots#botfather))
* **Google Sheets API credentials**
* **Google Gemini (PaLM) API credentials**
* **SerpAPI key**

---

## 📥 Setup Instructions

1. Clone this repository:

   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```

2. Import the workflow into your n8n instance:

   * Go to **n8n Dashboard** → **Workflows** → **Import from File**
   * Select `My workflow.json`

3. Configure credentials in n8n:

   * Telegram API
   * Google Sheets API
   * Google Gemini API
   * SerpAPI

4. Activate the workflow.

5. Start chatting with your bot on Telegram 🚀

---

## 🛠 Usage

* `/start` → Greets the user and explains available commands
* `/lang` → Allows user to change language preference (English / Bahasa Indonesia)
* Ask any question about **Futurescale Digital Technology** → Bot will answer based on Google Sheets FAQ
* Ask anything else → Bot will use SerpAPI to provide answers

---

## Screenshot

<img width="1164" height="947" alt="image" src="https://github.com/user-attachments/assets/c68cdec3-eef1-456a-ad72-c50839b296be" />


## 📌 Notes

* Responses about **Futurescale** are strictly based on the FAQ data in Google Sheets.
* If information is not available, bot responds with:

  > *"Maaf, informasi tersebut belum tersedia"* (for Indonesian)
  > *"Sorry, that information is not yet available."* (for English)

---

## 🤝 Contribution

Feel free to fork this project and enhance the workflow:

* Add more supported languages
* Expand FAQ data source
* Improve AI response templates

---

## 📄 License

This project is licensed under the MIT License.
