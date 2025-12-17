# ResilientMind Assessment

A professional resilience assessment tool powered by Gemini AI, designed for workshops and personal development training.

## Features

- **Scientific Assessment**: Measures 5 key pillars of resilience (Emotional Regulation, Optimism, Self-Efficacy, Social Support, Adaptability).
- **AI-Powered Analysis**: Uses Google Gemini AI to provide personalized coaching, identifying strengths and growth areas.
- **Interactive Visuals**: Radar charts and dynamic feedback.
- **PWA Ready**: Installable as a native-like app on mobile and desktop.
- **Print Friendly**: Generates clean, branded PDF reports.

## Getting Started

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Set up Environment**
   Create a `.env` file in the root directory:
   ```env
   API_KEY=your_google_gemini_api_key
   ```

3. **Run Development Server**
   ```bash
   npm run dev
   ```

## Tech Stack

- **Frontend**: React, TypeScript, Vite
- **Styling**: Tailwind CSS
- **AI**: Google GenAI SDK (Gemini 2.5 Flash)
- **Visualization**: Recharts
- **Icons**: Lucide React
