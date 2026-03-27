# Weather Agent with Tool Use

A conversational weather assistant built for CSAI 422 Assignment 3. The agent can fetch real-time weather data and perform calculations using OpenAI function calling.

## What It Does

This project implements three types of conversational agents:

1. **Basic Agent** - Simple weather queries
2. **Chain of Thought Agent** - Shows reasoning for complex questions
3. **Advanced Agent** - Handles multiple locations in parallel and multi-step workflows

## Setup

### 1. Install Dependencies

```bash
pip install openai python-dotenv requests
```

### 2. Get API Keys

You need two API keys:

- **OpenAI/Groq API**: For the language model
- **WeatherAPI**: Free from [weatherapi.com](https://www.weatherapi.com/)

### 3. Configure Environment

Create a `.env` file in the project folder:

```env
API_KEY=your_api_key_here
BASE_URL=https://api.groq.com/openai/v1
LLM_MODEL=llama-3.1-70b-versatile

WEATHER_API_KEY=your_weather_api_key_here
```

### 4. Run

```bash
python conversational_agent.py
```

## Usage Examples

**Basic weather query:**
```
You: What's the weather in Cairo?
Assistant: The current weather in Cairo is 24°C with clear skies...
```

**Temperature comparison:**
```
You: What's the temperature difference between Cairo and London?
Assistant: Let me check both cities... Cairo is 12°C warmer than London.
```

**Multiple locations:**
```
You: Compare the weather in Cairo, Riyadh, and London
Assistant: Cairo: 24°C, Riyadh: 28°C, London: 12°C...
```

## Features

- Real-time weather data from WeatherAPI
- Function calling with OpenAI-compatible APIs
- Parallel tool execution for faster multi-location queries
- Calculator tool for temperature comparisons
- Error handling and input validation

## Project Structure

```
conversational_agent.py - Main code with all three agent implementations
README.md - This file
```

## How It Works

The agent uses OpenAI's function calling feature to:
1. Understand when to fetch weather data
2. Call the WeatherAPI with the right parameters
3. Process the results and respond naturally

For complex queries, it can chain multiple tool calls together or execute them in parallel.

## Assignment Details

- **Course**: CSAI 422 - Machine Learning
- **Assignment**: 3 - Building Conversational Agents
- **Student**: Ibrahim, NewGiza University
- **Due Date**: March 18, 2026

## Notes

The `.env` file is not included in this repository for security. You need to create your own with your API keys.

For questions about implementation or features, check the code comments or reach out.
