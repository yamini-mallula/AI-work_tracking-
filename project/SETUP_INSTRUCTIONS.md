# FREE RAG Setup Instructions

## Step 1: Install Ollama (FREE LLM)

**Mac:**
```bash
brew install ollama
# OR download from https://ollama.ai/download
```

**Windows/Linux:**
Download from https://ollama.ai/download

**Start Ollama:**
```bash
ollama serve
```

**Pull required models (in new terminal):**
```bash
ollama pull nomic-embed-text  # For embeddings
ollama pull llama3.2          # For LLM (or use 'mistral' or 'phi3')
```

## Step 2: Install ChromaDB (FREE Vector DB)

```bash
pip install chromadb
# OR
pip3 install chromadb
```

**Start ChromaDB server:**
```bash
chroma run --path ./chroma_db
```

This runs on `http://localhost:8000` by default.

## Step 3: Install Node Dependencies

```bash
cd work_tracker_backend
npm install chromadb axios
```

## Step 4: Update package.json

Add to `work_tracker_backend/package.json` dependencies:
```json
"chromadb": "^1.8.1",
"axios": "^1.6.0"
```

## Step 5: Start Services

**Terminal 1 - ChromaDB:**
```bash
chroma run --path ./chroma_db
```

**Terminal 2 - Ollama:**
```bash
ollama serve
```

**Terminal 3 - Your Backend:**
```bash
cd work_tracker_backend
node index.js
```

**Terminal 4 - Frontend:**
```bash
cd work_tracker_frontend
npm start
```

## Step 6: Initial Data Indexing

Once everything is running, call the re-index endpoint:

```bash
curl -X POST http://localhost:5000/api/ai/reindex
```

Or use Postman/Thunder Client to POST to `http://localhost:5000/api/ai/reindex`

## Step 7: Test It!

Go to `http://localhost:3000/ai-assistant` and try:
- "show unpaid works for client [name]"
- "reports of worker [name]"
- "what is the status of work for client [name]"

## Troubleshooting

**ChromaDB not starting:**
- Make sure port 8000 is free
- Try: `chroma run --path ./chroma_db --port 8000`

**Ollama not working:**
- Check if models are downloaded: `ollama list`
- Pull models again if needed

**"Collection not found" error:**
- Run the re-index endpoint first

**Slow responses:**
- First query is slower (model loading)
- Subsequent queries are faster
- Consider using smaller model: `ollama pull phi3` (faster but less accurate)

## Cost: $0 - Everything is FREE!

- Ollama: Free, runs locally
- ChromaDB: Free, open source
- No API keys needed
- No monthly costs
