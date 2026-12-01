🚀 AI Career Copilot — Intelligent Resume Analyzer

An AI-powered resume analysis and career guidance web application built with Gemini 3.8 Flash. AI Career Copilot ingests raw PDF resumes, extracts structured candidate data, evaluates resume impact against target roles, and delivers actionable, tailored career recommendations.

✨ Key Features

📄 Resilient PDF Parsing Pipeline: Accurately extracts text and layout context from single-column, multi-column, and modern designed PDF resumes.

⚡ Fast Structured Extraction: Powered by Gemini 3.8 Flash with structured JSON schema outputs to reliably parse skills, work history, education, and measurable impact metrics.

🎯 Role-Specific Gap Analysis: Compares candidate profiles against target job descriptions or career tracks to highlight missing keywords, weak bullet points, and high-leverage improvements.

🛠️ Actionable Rewrite Suggestions: Generates concrete, metric-driven bullet point upgrades while preserving the candidate's authentic voice and experience.

🌐 Production-Ready Serverless Architecture: Built for seamless zero-config deployment on Vercel with secure server-side API handling.

🏗️ How It Works

[PDF Resume Upload] 
        │
        ▼
[Serverless PDF Text Extractor] ──► Sanitizes & normalizes raw layout text
        │
        ▼
[Gemini 3.8 Flash Inference]    ──► Structured JSON evaluation & scoring
        │
        ▼
[Interactive Career Dashboard]  ──► Strength breakdown, gaps & tailored rewrites


🛠️ Tech Stack

AI / LLM: Google Gemini API (gemini-3.8-flash)

Frontend: React / Next.js, Tailwind CSS

PDF Processing: Server-side PDF parsing (pdf-parse / pdfjs-dist)

Hosting & Deployment: Vercel

🚀 Getting Started

Prerequisites

Node.js v18.17+ or higher

npm, yarn, or pnpm

A Google Gemini API Key from Google AI Studio

Local Installation

Clone the repository:

git clone https://github.com/your-username/ai-career-copilot.git
cd ai-career-copilot


Install dependencies:

npm install


Configure environment variables:
Create a .env.local file in the root directory and add your Gemini API key:

GEMINI_API_KEY=your_gemini_api_key_here


Note: Never commit .env or .env.local to version control. Ensure .env* is listed in your .gitignore.

Start the development server:

npm run dev


Open http://localhost:3000 in your browser to test the app locally.

☁️ Deploying to Vercel

Push your repository to GitHub.

Import the project into your Vercel Dashboard.

In Project Settings → Environment Variables, add:

GEMINI_API_KEY = your_gemini_api_key_here

Click Deploy. Vercel will automatically build and host your application.

📁 Project Structure

├── app/ or pages/        # Application routes & serverless API endpoints
│   └── api/analyze/      # PDF ingestion & Gemini 3.8 Flash analysis route
├── components/           # Upload dropzone, score cards, and feedback UI
├── lib/                  # PDF parsing utilities & Gemini prompt schemas
├── public/               # Static assets
├── .env.example          # Template for required environment variables
└── README.md             # Project documentation


🔒 Security & Privacy

Uploaded resumes are processed in-memory during the analysis request and are not permanently stored on disk.

All Gemini API calls are routed through server-side endpoints so API credentials are never exposed to the client browser.

📄 License

This project is licensed under the MIT License. See the LICENSE file for details.
