# Start Services and Test AI

## Step 1: Install Dependencies

```bash
cd work_tracker_backend
npm install axios
```

## Step 2: Install Ollama (if not installed)

**Mac:**
```bash
brew install ollama
```

**Or download from:** https://ollama.ai/download

## Step 3: Start Ollama

**Terminal 1:**
```bash
ollama serve
```

**Terminal 2 (pull model):**
```bash
ollama pull llama3.2
# OR for faster: ollama pull phi3
```

## Step 4: Start Backend

**Terminal 3:**
```bash
cd work_tracker_backend
node index.js
```

You should see: `Server running on port 5000`

## Step 5: Test AI

**Terminal 4:**
```bash
cd work_tracker_backend
node test-ai.js
```

Or test manually with curl:

```bash
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "show unpaid works for client ABC"}'
```

## Quick Test Commands

**Check Ollama:**
```bash
curl http://localhost:11434/api/tags
```

**Check Backend Health:**
```bash
curl http://localhost:5000/api/ai/health
```

**Test Query:**
```bash
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "list all employees"}'
```

## Expected Output

When you run `node test-ai.js`, you should see:

```
🚀 Starting AI Query Service Tests
============================================================
✅ Ollama is running
✅ Backend is running
============================================================
🧪 Running test queries...

📝 Testing query: "show unpaid works for client ABC"
⏳ Generating query and fetching results...
✅ Response received (2000ms)

📊 Result:
────────────────────────────────────────────────────────────
Based on the query, I found 3 unpaid works for client ABC...
────────────────────────────────────────────────────────────

🔍 Generated Query:
{
  "model": "Work",
  "query": {
    "clientId": "...",
    "isPaid": false
  },
  "populate": ["clientId", "employeeId"]
}

📈 Records found: 3
```

## Troubleshooting

**"Ollama connection failed"**
- Make sure `ollama serve` is running in Terminal 1
- Check: `curl http://localhost:11434/api/tags`

**"Model not found"**
- Run: `ollama pull llama3.2`

**"Backend not running"**
- Make sure MongoDB is connected
- Check: `curl http://localhost:5000/api/ai/health`

**"axios not found"**
- Run: `npm install axios` in work_tracker_backend directory
