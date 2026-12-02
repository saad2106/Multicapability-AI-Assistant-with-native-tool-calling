# Multi-Capability AI Assistant

An interactive AI assistant built with Python, the OpenAI-compatible SDK (Groq), custom tool calling, and a Gradio web interface.

## Features & Capabilities

- **Chat Assistant (with Memory & Tools):** Maintains multi-turn conversation state (`chat_history`), supports resetting memory, and invokes tools automatically when needed.
- **Enhanced Email Writer:** Drafts structured emails with customizable tone (`formal`, `friendly`, `casual`) and optional background topic lookup.
- **Smart Summarizer:** Condenses text into `short`, `medium`, or `detailed` summaries and reports word-count reduction analytics.

## Tools Integrated

1. **Calculator (`calculate`):** Safely evaluates arithmetic and basic math expressions.
2. **Web Search (`web_search`):** Retrieves reference context for common topics.
3. **Data Analyzer (`analyze_data`):** Computes count, sum, average, min, and max for numeric lists.
4. **Weather Lookup (`get_weather`):** Queries the free [Open-Meteo](https://open-meteo.com/) Geocoding and Forecast APIs (no API key required) to return temperature (°C) and wind speed (km/h) for a given location and `YYYY-MM-DD` date.

## Project Structure

- `multi_capability_assistant.ipynb` — Google Colab notebook containing cells 1–6.
- `requirements.txt` — Python package dependencies.
- `.env.example` — Template for required environment variables.
- `.gitignore` — Excludes secrets, caches, and local environment files from Git.
- `README.md` — Project documentation.

## Setup & How to Run (Google Colab)

1. Open the notebook in Google Colab and add `GROQ_API_KEY` to **Colab Secrets** (left sidebar key icon) or load it via `.env`.
2. Run **Cell 1** and **Cell 2** to install dependencies (`openai`, `python-dotenv`, `requests`, `gradio`).
3. Run **Cell 3** through **Cell 5** in order to initialize the client, tools, and `MultiCapabilityAssistant`.
4. Run **Cell 6** to launch the Gradio interface and open the generated local or public `.gradio.live` link.

## Example Prompts

- `"Calculate 15% of 240"`
- `"What is the temperature and wind speed in Sialkot on 2026-12-03?"`
- `"Analyze [12, 18, 24, 30] and give me the average and max"`
- `"What did I just ask you to calculate?"`
