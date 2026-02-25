# DocMind — RAG Frontend

A clean, minimal frontend for the Enterprise RAG System. Upload documents and ask questions — all from the browser.

## Features
- 📄 Upload PDF, DOCX, TXT, Markdown
- 🔍 Ask questions with citation grounding
- 📊 See latency, chunk count, similarity scores
- 🗂 Manage and filter by specific documents
- 🌐 Works with any RAG API endpoint

## Setup

### Option 1 — GitHub Pages (free hosting)
1. Fork or push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your frontend is live at `https://YOUR_USERNAME.github.io/rag-frontend`

### Option 2 — Open locally
Just open `index.html` in your browser — no server needed.

## Usage
1. Open the app
2. Enter your API URL (e.g. `http://your-ec2-ip:8000`)
3. Click **Connect**
4. Upload a document
5. Wait for status → **ready**
6. Type a question and click **Ask**

## Connecting to your RAG API
The frontend connects to your RAG backend running on EC2 or locally.

Make sure CORS is enabled on your backend (it already is in the provided `app/main.py`).

If your backend is on EC2, use:
```
http://YOUR-EC2-PUBLIC-IP:8000
```
