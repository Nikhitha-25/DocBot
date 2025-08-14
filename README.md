DocBot

DocBot is an AI-powered chatbot that retrieves answers from uploaded documents using LangChain, Pinecone, and LLaMA 3. Users can ask questions in natural language, and DocBot finds the most relevant information from your documents.

## Dataset

This project uses **The Gale Encyclopedia of Medicine (Third Edition)** as a reference source.

Due to file size limits, the PDF is **not included** in this repository.  
Please place the file manually in the `Data/` folder before running the code:



#Features

Upload PDFs, DOCX, or text files to create a knowledge base.
Uses vector embeddings for fast and accurate retrieval.
Generates responses using LLaMA 3 through Ollama.
Simple Flask web interface for easy interaction.
Stores and searches document embeddings using Pinecone.

#Tech Stack

Backend: Python, Flask, LangChain
Vector Store: Pinecone
AI Model: LLaMA 3 (via Ollama)
Frontend: HTML, CSS, JavaScript

#Installation

1. Clone the repository:
   git clone https://github.com/Nikhitha-25/DocBot.git
   cd DocBot

2. Create and activate a virtual environment:
   python -m venv ragenv
   ragenv\Scripts\activate

3. Install dependencies:
   pip install -r requirements.txt

4. Set your environment variables (if any):
   set PINECONE_API_KEY=your_pinecone_key
   set PINECONE_ENV=your_pinecone_env

#Folder Structure

# Folder Structure

DocBot/
│
├─ app.py                # Flask backend
├─ templates/            # HTML frontend files
│   └─ index.html
├─ static/               # CSS and JS files
├─ Data/                 # Data files (not included in repo)
│   └─ Medical_book.pdf  # Large reference book used for training (must be added manually)
├─ ragenv/                # Virtual environment (excluded from Git tracking)
├─ requirements.txt       # Python dependencies
├─ README.md              # Project documentation
└─ other project files







