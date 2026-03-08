# KisanMitra (Farmer's Friend) 🌾

KisanMitra is a comprehensive, AI-powered agricultural assistant designed to help farmers with crop diagnosis, real-time market insights, and voice-assisted guidance. 

This repository contains both the **Web Dashboard** and the **Mobile App**.

---

## 🏗️ Project Structure
This is a monorepo containing two main parts:
1. `agribuddy-ai/` - The Web Application, Backend API, and WhatsApp Bot
2. `mobile/` - The React Native (Expo) Mobile Application

---

## 🚀 1. Setting up the Web App & Backend (`agribuddy-ai`)
The web portion contains the React frontend, the Express backend, and the Python AI API.

### Prerequisites (Web)
- Node.js (v18+)
- Python (v3.10+)
- PostgreSQL Database (Neon/Supabase)

### Setup Steps
1. Navigate to the web directory:
   ```bash
   cd agribuddy-ai
   ```
2. Install Node dependencies:
   ```bash
   npm install
   ```
3. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure Environment Variables:
   Create a `.env` file inside `agribuddy-ai/` and add the following keys:
   ```env
   DATABASE_URL="your-postgresql-url"
   VITE_GEMINI_API_KEY="your-gemini-key"
   TWILIO_ACCOUNT_SID="your-twilio-sid"
   TWILIO_AUTH_TOKEN="your-twilio-token"
   ```

### Running the Web App
You can start the entire web stack (Frontend, Node API, Python API, and Bot) with a single command:
```bash
npm run dev
```

---

## 🤖 2. Setting up the WhatsApp Bot (`agribuddy-ai/whatsapp-bot`)
The WhatsApp bot provides instant crop diagnosis and market prices via text, powered by Twilio.

### Setup Steps
1. Navigate to the bot directory:
   ```bash
   cd agribuddy-ai/whatsapp-bot
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure Environment Variables:
   Create a `.env` file inside `whatsapp-bot/` and add your Twilio credentials:
   ```env
   TWILIO_ACCOUNT_SID="your-twilio-sid"
   TWILIO_AUTH_TOKEN="your-twilio-token"
   GEMINI_API_KEY="your-gemini-key"
   ```

### Running the Bot
Start the bot server on port 3000:
```bash
node bot.js
```
*Note: To receive messages from Twilio during local development, use **ngrok** to expose port 3000 and paste the ngrok URL into your Twilio WhatsApp Sandbox Webhook settings.*

---

## 📱 2. Setting up the Mobile App (`mobile`)
The mobile application is built using Expo and connects directly to the `agribuddy-ai` backend for its logic.

### Prerequisites (Mobile)
- Node.js
- [Expo Go](https://expo.dev/client) installed on your iOS/Android device

### Setup Steps
1. Navigate to the mobile directory:
   ```bash
   cd mobile
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure Environment Variables:
   Create a `.env` file inside `mobile/` and add the following keys:
   ```env
   EXPO_PUBLIC_API_URL="http://your-local-ip:5000/api"
   ```
   *(Note: Replace `your-local-ip` with your computer's actual IPv4 address so your phone can connect to the local server).*

### Running the Mobile App
1. Start the Expo server:
   ```bash
   npx expo start
   ```
2. Scan the QR code with your phone's camera (iOS) or the Expo Go app (Android).

---

## 🌟 Key Features
* **AI Crop Disease Diagnosis:** Snap a photo of a leaf and get instant disease identification using TensorFlow/Gemini.
* **Voice Assistant:** Native voice interactions in local languages (Hindi/Punjabi) for accessible farming advice.
* **IoT Hardware Dashboard:** Monitor live soil moisture and temperature feeds from ESP32 sensors.
* **WhatsApp Bot:** Access AI crop diagnostics and market prices directly through WhatsApp. 


## 🛠️ Built With
- **Frontend:** React, Vite, TailwindCSS, React Native (Expo Go)
- **Backend:** Node.js, Express, Python (FastAPI/Flask)
- **Database:** PostgreSQL (Drizzle ORM)
- **AI/ML:** Google Gemini Pro Vision, TensorFlow Lite
