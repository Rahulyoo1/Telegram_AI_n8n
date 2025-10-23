# Telegram Chatbot Workflow (n8n + ChatGPT)

This project enables a Telegram chatbot named `myworkrahulyadav_bot` to interact intelligently with users through the OpenAI ChatGPT model. The workflow is built using n8n and runs locally.

---

## ⚙️ Prerequisites

1. **n8n Installed Locally**
   - Install via npm or Docker.
   - Start with `n8n start`.

2. **Telegram Bot**
   - Create a bot using BotFather.
   - Copy the **Bot Token**.

3. **OpenAI API Key**
   - Generate from [https://platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys).

4. **Expose Localhost (Optional)**
   - For external Telegram access, use [ngrok](https://ngrok.com/):
     ```bash
     ngrok http 5678
     ```

---

## 🧩 Workflow Node Structure

### 1. **Telegram Trigger Node**
- **Trigger Type:** Updates
- **Bot Token:** Your Telegram bot token from BotFather
- **Webhook:** Automatically handled by n8n

### 2. **Set Node (Extract Message)**
| Field | Expression | Description |
|--------|-------------|-------------|
| `chat_id` | `={{ $json.message.chat.id }}` | Stores chat ID |
| `message_text` | `={{ $json.message.text }}` | Stores user message |

### 3. **OpenAI Node (ChatGPT)**
- **Resource:** Completion
- **Model:** gpt-3.5-turbo (or gpt-4 if available)
- **Prompt:**
  ```text
  You are a helpful assistant responding to user messages on Telegram.
  User message: {{$json.message_text}}
  ```

### 4. **Telegram Send Message Node**
| Field | Value |
|--------|--------|
| **Chat ID** | `={{ $json.chat_id }}` |
| **Text** | `={{ $json.choices[0].message.content }}` |

---

## 🔗 Node Connections

`Telegram Trigger → Set Message Node → OpenAI Node → Telegram Send Message Node`

---

## 🧠 Example

**User:** Hi, who are you?  
**Bot:** Hello! I’m your personal assistant built by Rahul Yadav using ChatGPT and n8n.

---

## 🚀 Run the Workflow

1. Open n8n Editor UI at [http://localhost:5678](http://localhost:5678)
2. Import the workflow
3. Replace your **Telegram Bot Token** and **OpenAI API Key**
4. Activate the workflow
5. Send a message to your bot on Telegram

---

## 📜 Author
**Rahul Yadav**  
Created for local AI chatbot testing using n8n + ChatGPT.
