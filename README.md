# 🌾 Crop Mitra – AI-Powered Crop & Market Advisor for Farmers
---

## 📌 Project Overview

**Crop Mitra** is an AI-powered agricultural assistant designed to help farmers access essential farming information through a simple Telegram chatbot.

The system uses Generative AI, workflow automation, external APIs, and database integration to provide farmers with agricultural guidance, weather forecasts, crop health assistance, and market price information.

Our goal is to make agricultural information more accessible and help farmers make informed decisions through an easy-to-use conversational interface.

## 🎯 Problem Statement

Farmers often face difficulties accessing timely and reliable agricultural information, including:

- Weather forecasts and rainfall alerts.
- Crop diseases and pest-related information.
- Current agricultural market prices.
- Personalized farming guidance.
- Agricultural information in their preferred language.

Crop Mitra aims to address these challenges through an AI-powered conversational platform.

## 💡 Proposed Solution

Crop Mitra provides a Telegram-based interface where farmers can interact with an AI assistant using text, images, and other supported inputs.

The AI Agent understands farmer queries and connects with specialized workflows to retrieve relevant information and generate appropriate responses.

## ✨ Key Features

### 1. 🤖 AI-Powered Telegram Chatbot

- Simple conversational interface for farmers.
- Integrated with Google Gemini AI.
- Understands farmer queries and generates responses.
- Supports agricultural assistance through Telegram.

### 2. 👨‍🌾 Farmer Profile Management

- Collects farmer information such as name, village, district, state, language, and crops.
- Stores farmer details using Supabase.
- Supports retrieving and updating farmer profiles.

### 3. 🧠 AI Agent & Conversation Memory

- Uses an AI Agent to understand user queries.
- Maintains conversation context using memory.
- Supports multi-turn conversations.
- Provides more personalized interactions.

### 4. 🌦️ Weather Advisory

- Integrates weather forecast information.
- Helps farmers understand upcoming weather conditions.
- Supports planning agricultural activities based on weather information.

### 5. 🌱 Crop Health Assistance

- Provides crop-related health guidance.
- Uses image-based and text-based inputs where supported.
- Helps farmers understand possible crop diseases and problems.

### 6. 📊 Market Price Advisor

- Retrieves agricultural market price information.
- Uses mandi price data sources.
- Helps farmers compare market prices and understand price trends.

### 7. 📚 RAG-Based Agricultural Knowledge

- Uses Retrieval-Augmented Generation (RAG).
- Processes agricultural documents and knowledge sources.
- Uses embeddings and a vector database to retrieve relevant information.

### 8. 💬 Reply Builder

- Organizes and simplifies AI-generated responses.
- Supports responses in the farmer's preferred language.
- Delivers the final response through Telegram.

## 🏗️ System Architecture

The Crop Mitra system follows a modular workflow-based architecture.

```text
             👨‍🌾 FARMER
                  |
                  v
          TELEGRAM BOT
                  |
                  v
          n8n CORE WORKFLOW
                  |
                  v
           AI AGENT (GEMINI)
                  |
                  v
       INTENT UNDERSTANDING
                  |
        +---------+----------+
        |         |          |
        v         v          v
     WEATHER    CROP       MARKET
     ADVISOR   HEALTH      ADVISOR
        |         |          |
        +---------+----------+
                  |
          FARMER DATABASE
             & MEMORY
                  |
                  v
          REPLY BUILDER
                  |
                  v
          TELEGRAM RESPONSE
                  |
                  v
                FARMER
```

## ⚙️ Eight n8n Workflows

| Workflow                     | Responsibility                                 |
| ---------------------------- | ---------------------------------------------- |
| WF01 – Crop & Market Advisor | Main Telegram interaction and AI orchestration |
| WF02 – Farmer Database       | Farmer profile management                      |
| WF03 – Conversation Memory   | Conversation context management                |
| WF04 – Crop Health           | Crop health assistance                         |
| WF05 – RAG Ingestion         | Agricultural knowledge processing              |
| WF06 – Weather Forecast      | Weather information retrieval                  |
| WF07 – Market Price Advisor  | Agricultural market price information          |
| WF08 – Reply Builder         | Response formatting and delivery               |

## 🛠️ Technologies Used

| Category            | Technologies                |
| ------------------- | --------------------------- |
| AI Model            | Google Gemini AI            |
| Workflow Automation | n8n                         |
| Chatbot Interface   | Telegram Bot API            |
| Database            | Supabase                    |
| Vector Database     | Qdrant                      |
| RAG Framework       | LangChain                   |
| Embedding Model     | Hugging Face                |
| Weather Data        | Open-Meteo API              |
| Market Data         | Agmarknet / data.gov.in API |
| Programming         | Python, JavaScript          |
| Version Control     | Git, GitHub                 |

## 🔄 How It Works

1. The farmer sends a message to the Crop Mitra Telegram bot.
2. The Telegram Trigger receives the message through n8n.
3. The AI Agent powered by Google Gemini understands the farmer's query.
4. The system identifies the required agricultural service.
5. The relevant specialized workflow processes the request.
6. Required information is retrieved from APIs, databases, or the agricultural knowledge base.
7. The response is generated and formatted.
8. The final response is delivered to the farmer through Telegram.

## 🚀 Installation & Setup

### Prerequisites

- n8n (cloud or self-hosted)
- Telegram account
- Telegram Bot Token
- Google Gemini API Key
- Supabase account
- Required external API access

### Step 1: Clone the Repository

```bash
git clone https://github.com/hariyadapalli24/crop-mitra-ai-farming-advisor.git

cd "Crop and market advisor"
```

### Step 2: Set Up Telegram Bot

1. Open Telegram.
2. Search for `@BotFather`.
3. Create a new bot using `/newbot`.
4. Copy the generated bot token.
5. Configure Telegram credentials inside n8n.

### Step 3: Configure Google Gemini

1. Obtain an API key from Google AI Studio.
2. Add the Gemini API credentials to n8n.
3. Configure the Google Gemini Chat Model.
4. Connect it to the AI Agent node.

### Step 4: Configure Supabase

1. Create a Supabase project.
2. Configure the required farmer database tables.
3. Add Supabase credentials inside n8n.
4. Connect the database workflows.

### Step 5: Import n8n Workflows

1. Open your n8n instance.
2. Select the workflow import option.
3. Import the workflow JSON files from the `workflows/` directory.
4. Configure the required credentials and API connections.
5. Connect the workflows according to the system architecture.

### Step 6: Activate the Workflow

1. Verify the Telegram Trigger.
2. Test the AI Agent.
3. Verify database and API connections.
4. Activate or publish the main workflow.
5. Open your Telegram bot and send a test message.

## 🔐 Environment Variables & Security

Store API keys and credentials securely.

Example configuration:

```env
GEMINI_API_KEY=your_gemini_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_api_key
```



## 📸 Project Screenshots

Add your project screenshots to the `screenshots/` folder and update the image paths below.

### Telegram Bot Interface



### n8n Workflow Architecture



### Farmer Interaction



## 🎯 Project Objectives

- Make agricultural information more accessible to farmers.
- Provide AI-powered farming assistance.
- Help farmers access weather and market information.
- Simplify farmer interactions through Telegram.
- Explore the practical applications of AI and workflow automation in agriculture.

## 🔮 Future Enhancements

- Improve regional language support.
- Enhance crop disease detection accuracy.
- Add more personalized crop recommendations.
- Improve weather-based agricultural alerts.
- Expand market price coverage.
- Introduce voice-based farmer interactions.
- Improve database reliability and scalability.

## 👥 Team Members

Add your project team members here.

## 🎓 Project & Training

Developed as part of the Generative AI, Computer Vision, and AI Automation training at **Innomatics Research Labs**, in collaboration with **Malla Reddy University**.

## 🙏 Acknowledgements

We sincerely thank Innomatics Research Labs, Malla Reddy University, and our mentors for their guidance, support, and opportunity to work on this project.

---

## ⭐ Conclusion

Crop Mitra demonstrates how Generative AI, workflow automation, APIs, and database technologies can be combined to develop practical agricultural solutions.

**Making farming information accessible, one conversation at a time! 🌾**

If you find this project interesting, consider giving this repository a ⭐.
