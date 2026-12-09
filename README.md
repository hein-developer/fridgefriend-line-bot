# FridgeFriend 🍳

FridgeFriend is an AI-powered LINE chatbot that helps users manage ingredients, discover recipes, plan meals, and track nutrition.

# Try the Project

LINE Bot: https://line.me/R/ti/p/@643soesy

Live Server: https://fridgefriend-line-bot.onrender.com

GitHub Repository: https://github.com/hein-developer/fridgefriend-line-bot

## Features

- AI-powered recipe suggestions based on available ingredients
- Ingredient recognition from images
- Pantry management
- 3-day meal planning
- Calorie and protein tracking
- Receipt scanning
- Voice message input
- Multilingual support (English, Thai, and Burmese)

## Tech Stack

- Node.js
- Express.js
- LINE Messaging API
- Google Gemini API
- JSON file storage

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/hein-developer/fridgefriend-line-bot.git
cd fridgefriend-line-bot
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file using `.env.example` as a reference.

Add your own credentials:

```env
CHANNEL_ACCESS_TOKEN=
CHANNEL_SECRET=
GEMINI_API_KEY=
PORT=3000
```

### 4. Start the application

```bash
npm start
```

To connect the chatbot to LINE, configure the LINE Messaging API webhook with your application's public HTTPS URL.

## Deployment

The application is deployed on Render and integrated with the LINE Messaging API.

The free hosting plan may cause a short delay when the service wakes up after inactivity.

## Database

The application creates `db.json` automatically when needed.

`db.example.json` provides an example of the database structure.

## Project Purpose

This project explores how AI can make everyday cooking, ingredient management, and meal planning easier through a conversational chatbot.

## Screenshots

### 1. Welcome & Chatbot Introduction
![Welcome](fridgefriend-bot/screenshots/01-welcome.png)

### 2. AI Ingredient Recognition
![Ingredient Recognition](fridgefriend-bot/screenshots/02-ingredient-recognition.png)

### 3. AI Recipe Recommendations
![Recipe Recommendations](fridgefriend-bot/screenshots/03-recipe-recommendations.png)

### 4. Step-by-Step Cooking Instructions
![Cooking Instructions](fridgefriend-bot/screenshots/04-cooking-instructions.png)