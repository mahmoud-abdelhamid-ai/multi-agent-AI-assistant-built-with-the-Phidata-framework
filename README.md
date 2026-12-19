# Multi-Agent Financial AI Analyst

A sophisticated financial analysis system built with the Phidata framework that combines web search capabilities and financial data analysis using multiple AI agents.

## Project Overview

This project implements a multi-agent system consisting of:
1. **Web Search Agent**: Performs web searches to gather relevant information using DuckDuckGo
2. **Finance AI Agent**: Analyzes financial data using YFinance tools, including:
   - Stock price analysis
   - Analyst recommendations
   - Stock fundamentals
   - Company news tracking
3. **Multi-AI Agent**: Coordinates between the web search and finance agents to provide comprehensive analysis

## Features

- Real-time stock market data analysis
- Web search integration for market research
- Company financial fundamentals analysis
- Latest news tracking for selected stocks
- Interactive playground interface
- Analyst recommendations tracking
- Markdown-formatted outputs
- Tabulated data presentation

## Prerequisites

- Python 3.12
- Conda package manager
- PHI API key
- GROQ API key
- Internet connection for web searches and financial data retrieval

## Installation

1. Clone the repository:
```powershell
git clone https://github.com/mahmoud-abdelhamid-ai/multi-agent-AI-assistant-built-with-the-Phidata-framework.git
cd multi-agent-AI-assistant-built-with-the-Phidata-framework
```

2. Create and activate a new Conda environment:
```powershell
conda create -n financial-ai python=3.12
conda activate financial-ai
```

3. Install the required packages:
```powershell
pip install -r src/requirements.txt
```

4.Setup the environment variables

```bash
cp .env.example .env
```

## Running the Application

1. Ensure you're in the project directory and your Conda environment is activated:
```powershell
conda activate financial-ai
```

2. Run the playground application:
```powershell
cd src
python playground.py
```

The application will start and be accessible through your web browser at `http://localhost:7777`.

## Usage

- Use the interactive playground to input queries about stocks or financial information
- The system will automatically coordinate between the web search and financial analysis agents
- Results will be displayed in a formatted, easy-to-read manner with tables and markdown formatting
- Sources are automatically included with the results

## Project Structure

```
├── LICENSE
├── README.md
├── src/
│   ├── playground.py        # Main applicationfile
│   ├── requirements.txt     # Python dependencies
│   └── .env.example         # Example environment 
```

## Technologies Used

- Phidata Framework
- OpenAI Models (Groq)
- YFinance Tools
- DuckDuckGo Search API
- Python 3.12

## Environment Variables

The following environment variables are required:
- `PHI_API_KEY`: Your Phidata API key
- 'GROQ_API_KEY': Your Groq API key

## License

This project is licensed under the terms of the LICENSE file included in the repository.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.