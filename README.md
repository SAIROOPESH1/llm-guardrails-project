# LLM Guardrails Workshop

A FastAPI and Gemini workshop that demonstrates input filtering, response generation, and output filtering through an interactive security pipeline.

## Run locally

Use Python 3.11 or newer. Install dependencies with `pip install -r requirements.txt`, set `GEMINI_API_KEY` in a local `.env` file, then run `uvicorn app:app --reload`. Open http://localhost:8000.

Optionally set `GEMINI_MODEL` to a model available to your Gemini API account. Never commit your API key.

The keyword and phrase checks are educational heuristics and do not provide comprehensive protection against prompt injection. Public deployments can incur Gemini API usage costs.

## Deployment

Deploy the repository to Vercel with the FastAPI preset and set `GEMINI_API_KEY` in the project's environment variables.
