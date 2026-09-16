📱 Intelligent Product Review Assistant

An AI-powered, end-to-end Python application that helps users research smartphones, compare real-time prices, analyze customer reviews using RAG, and discover smart recommendations based on their specific budget and feature priorities.

🚀 Overview

The Intelligent Product Review Assistant reduces the friction of buying a new smartphone. Instead of manually cross-referencing prices and reading hundreds of reviews, this tool aggregates data from across the web and uses Large Language Models (LLMs) to synthesize the information.

Users can select a brand and model, view price comparisons across major retailers (Amazon, Flipkart, Official Stores), read AI-generated review summaries, and get data-driven recommendations for alternative phones.

✨ Key Features

Live Price Aggregation & Comparison: Fetches real-time shopping data from Amazon, Flipkart, and Official Stores using SerpApi and Playwright to find the cheapest and most trusted options.

RAG-Powered Review Intelligence: Stores scraped reviews in a local vector database and retrieves contextually relevant reviews to generate instant AI summaries (Sentiment, Strengths, Weaknesses).

Smart Recommendation Engine: Filters a database of popular smartphones based on user budget and priority (e.g., Camera, Battery, Gaming) to recommend the best value alternative.

Automated Data Pipelines: Includes CLI scripts to seamlessly scrape GSMArena and populate/migrate the ChromaDB vector store.

Interactive Dashboard: A clean, responsive Streamlit frontend featuring Pandas-driven comparison tables and visual metric charts.

🛠️ Tech Stack

Language: Python 3.11

Frontend: Streamlit

AI & LLMs: Groq API (llama-3.1-8b-instant), LangChain

Vector Database & Embeddings: ChromaDB, SentenceTransformers (all-MiniLM-L6-v2)

Web Scraping & APIs: SerpApi (Google Shopping), Playwright, BeautifulSoup4, Requests

Data Manipulation: Pandas, Plotly

📂 Project Structure

app.py - Main Streamlit application file and UI dashboard.

Scraping & APIs:

product_search.py, amazon_scraper.py, flipkart_scraper.py, official_store.py - Price scraping and API search integrations.

gsmarena_scraper.py, gsmarena_reviews.py - Web scraping scripts for gathering phone metadata and user reviews.

AI & Analysis:

review_rag.py, analysis.py - LLM integrations using Groq for analysis and review summarization.

Database & RAG Pipeline:

review_vector_store.py, migrate_phone_db_to_chroma.py, populate_reviews.py - ChromaDB vector store setup, metadata migrations, and review population.

Recommendation & Comparison Logic:

recommendation_engine.py, smart_ai_recommender.py - Recommendation logic based on budgets and user priorities.

comparison_dashboard.py, comparsion_engine.py, phone_scorecard.py - Feature scoring and visual data comparisons.

store_scores.py, store_scores_2.py - Rating logic for finding the most trusted stores.

Data & Utilities:

storage_variants.py, phone_reviews.py - Hardcoded mappings for storage options and fallback review data.

utils.py - Core utility functions (e.g., price extraction regex).

requirements.txt, runtime.txt - Deployment and environment configurations.

⚙️ Local Setup & Installation

1. Clone the repository

git clone https://github.com/yourusername/intelligent-product-review-assistant.git
cd intelligent-product-review-assistant


2. Set up a virtual environment

python3.11 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate


3. Install dependencies

pip install -r requirements.txt
playwright install chromium


4. Configure Environment Variables
Create a .env file in the root directory and add your API keys:

GROQ_API_KEY=your_groq_api_key_here
SERPAPI_API_KEY=your_serpapi_api_key_here


5. Initialize the Vector Database
Populate ChromaDB with phone metadata and reviews before launching the app:

python migrate_phone_db_to_chroma.py --apply
python populate_reviews.py --source gsmarena --apply


6. Run the Application

streamlit run app.py


🧠 Future Roadmap

Deploy cloud infrastructure using Streamlit Community Cloud or AWS.

Expand the recommendation engine to dynamically pull specifications via APIs instead of local dictionaries.

Integrate YouTube video review transcripts into the RAG pipeline for deeper analysis.

Built with ❤️ by Bhuvaneswar reddy - https://www.linkedin.com/in/pbhuvaneswarreddy/
