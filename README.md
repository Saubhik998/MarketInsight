# Market Insight

[![License](https://img.shields.io/github/license/Saubhik998/MarketInsight)](https://github.com/Saubhik998/MarketInsight/blob/main/LICENSE) [![Stars](https://img.shields.io/github/stars/Saubhik998/MarketInsight)](https://github.com/Saubhik998/MarketInsight)

Maintained by **Saubhik Dey** ([Saubhik998](https://github.com/Saubhik998)).

An AI-powered stock market analysis platform that provides comprehensive financial data and intelligent insights through a conversational interface.

## Overview

Market Insight leverages advanced AI agents to deliver real-time stock market information, financial analysis, and investment insights. The platform combines the power of LangChain and OpenAI's language models with Yahoo Finance data to create an intelligent assistant for stock market research.

## Technology Stack

**Backend:**
- FastAPI for high-performance API endpoints
- LangChain & LangGraph for AI agent orchestration
- OpenAI GPT models for intelligent responses
- YFinance for financial data retrieval
- Langfuse for observability and tracing

**Frontend:**
- Modern React-based interface
- Real-time streaming responses
- Responsive design for all devices

## Getting Started

### Prerequisites
- Python 3.13+ and uv
- Node.js (for frontend)
- Thesys API key (OpenAI-compatible endpoint)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Saubhik998/MarketInsight.git
   cd MarketInsight
   ```
2. Install Python dependencies:
   ```bash
   uv sync
   ```
3. Copy `.env.example` to `.env` and fill in your own credentials.
4. Install frontend dependencies:
   ```bash
   cd frontend
   npm install
   cd ..
   ```
5. Run the backend server:
   ```bash
   uv run python main.py
   ```
6. In a separate terminal from the repository root, run the frontend development server:
   ```bash
   cd frontend
   npm run dev
   ```
7. Access the API at `http://localhost:8000` and frontend at `http://localhost:3000`

## Project Structure

```
MarketInsight/
├── MarketInsight/
│   ├── components/ # AI agent configuration
│   └── utils/      # Tools and utilities
├── config/         # Configuration files
├── frontend/       # React frontend application
└── main.py         # FastAPI server entry point
```

## API Capabilities

The platform provides 16 specialized tools for comprehensive stock analysis:
- Stock price tracking
- Historical data analysis
- Financial statements (Balance Sheet, Income Statement, Cash Flow)
- Company information and ratios
- Dividend and split history
- Ownership and holder data
- Insider transactions
- Analyst recommendations
- Company ticker lookup

## Deployment

Local development uses the Vite proxy at /api/chat. For production, replace VITE_API_URL in frontend/.env.production with your deployed backend URL ending in /api/chat. Keep Thesys and Langfuse credentials private in the backend environment. Never expose secrets via VITE_ variables.

## License and attribution

Original MarketInsight source is distributed with the GNU GPL v3 LICENSE, retained unchanged. No original author name is identified in the supplied source. This maintained version was modified on 2026-12-09 for Saubhik Dey: documentation, maintainer metadata, frontend credit and deployment configuration. Core agent and tools are unchanged.
