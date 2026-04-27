# Simple AI Query Setup (No Vector DB!)

## What Changed?
- ❌ Removed: ChromaDB, vector embeddings, document indexing
- ✅ Added: Direct MongoDB query generation from natural language
- 🚀 Result: Simpler, faster, always up-to-date

## Setup (2 Steps Only!)

### Step 1: Install Ollama
```bash
# Mac
brew install ollama

# Or download from https://ollama.ai
```

**Start Ollama:**
```bash
ollama serve
```

**Pull model (in new terminal):**
```bash
ollama pull llama3.2
# OR for faster/smaller: ollama pull phi3
```

### Step 2: Install Node Package
```bash
cd work_tracker_backend
npm install axios
```

That's it! No ChromaDB, no vector database, no indexing needed.

## How It Works

1. User asks: "show unpaid works for client ABC"
2. AI reads your MongoDB schema
3. AI generates: `Work.find({ clientId: ..., isPaid: false })`
4. Query executes directly on MongoDB
5. Results returned instantly

## Test It

1. Start Ollama: `ollama serve`
2. Start your backend: `node index.js`
3. Go to `/ai-assistant`
4. Ask: "show unpaid works for client [name]"

## Example Queries

- "show unpaid works for client ABC"
- "reports of worker John"
- "what is the status of work for client XYZ"
- "list all completed works"
- "show all clients assigned to employee Smith"
- "how many unpaid bills are there"
- "show all works with status pending documents"

## Benefits

✅ **Simpler** - No vector DB to manage
✅ **Faster** - Direct queries, no indexing
✅ **Always Current** - Queries live data
✅ **Free** - Only Ollama needed
✅ **Better for Structured Queries** - Perfect for your use case

## Troubleshooting

**"Ollama connection failed"**
- Make sure `ollama serve` is running
- Check `OLLAMA_URL` in .env (default: http://localhost:11434)

**"Model not found"**
- Run: `ollama pull llama3.2`

**"Query generation failed"**
- Try rephrasing your question
- Make sure model names in query match your schema (Client, Employee, Work)

## Cost: $0 - Completely FREE!
