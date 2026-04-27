# Quick Start - Test AI Query Service

## Prerequisites Check

1. **Install axios** (if not installed):
   ```bash
   cd work_tracker_backend
   npm install axios
   ```

2. **Install Ollama** (if not installed):
   ```bash
   brew install ollama
   # OR download from https://ollama.ai
   ```

## Start Services

### Terminal 1: Start Ollama
```bash
ollama serve
```

### Terminal 2: Pull Model (one-time)
```bash
ollama pull llama3.2
```

### Terminal 3: Start Backend
```bash
cd work_tracker_backend
node index.js
```

Wait for: `Server running on port 5000`

## Test the AI

### Option 1: Use Test Script
```bash
cd work_tracker_backend
node test-ai.js
```

### Option 2: Use curl
```bash
# Test query
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "show unpaid works for client ABC"}'
```

### Option 3: Use Frontend
1. Start frontend: `cd work_tracker_frontend && npm start`
2. Go to: http://localhost:3000/ai-assistant
3. Ask: "show unpaid works for client [name]"

## Example Test Queries

```bash
# List all employees
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "list all employees"}'

# Show unpaid works
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "show unpaid works for client ABC"}'

# Get worker reports
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "reports of worker John"}'

# Check work status
curl -X POST http://localhost:5000/api/ai/query \
  -H "Content-Type: application/json" \
  -d '{"query": "what is the status of work for client XYZ"}'
```

## Verify Services

**Check Ollama:**
```bash
curl http://localhost:11434/api/tags
```

**Check Backend:**
```bash
curl http://localhost:5000/api/ai/health
```

## Expected Response Format

```json
{
  "success": true,
  "answer": "Based on your query, I found 3 unpaid works...",
  "count": 3,
  "query": {
    "model": "Work",
    "query": {
      "clientId": "...",
      "isPaid": false
    },
    "populate": ["clientId", "employeeId"]
  }
}
```

## Troubleshooting

- **"Ollama not found"**: Install Ollama first
- **"Connection refused"**: Make sure Ollama is running (`ollama serve`)
- **"Model not found"**: Pull the model (`ollama pull llama3.2`)
- **"Backend error"**: Check MongoDB connection in backend logs
