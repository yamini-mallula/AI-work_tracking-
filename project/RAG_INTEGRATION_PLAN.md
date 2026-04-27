# RAG AI Integration Plan for Work Tracker Application

## Overview
Integrate Retrieval-Augmented Generation (RAG) to enable natural language queries like:
- "show unpaid works for client x"
- "reports of worker y"
- "what is the status of work for client ABC?"
- "how many completed works does employee John have?"

## Architecture Overview

```
User Query → Frontend Chat Interface → Backend RAG API → LLM + Vector DB → MongoDB → Response
```

## Technology Stack Options

### Option 1: OpenAI + Pinecone (Recommended for Quick Start)
- **Embeddings**: OpenAI `text-embedding-3-small` or `text-embedding-ada-002`
- **LLM**: OpenAI GPT-4 or GPT-3.5-turbo
- **Vector DB**: Pinecone (managed, easy setup)
- **Framework**: LangChain.js (optional but recommended)

**Pros**: Easy setup, high quality, managed services
**Cons**: API costs, requires API keys

### Option 2: Open Source (Cost-Effective)
- **Embeddings**: Hugging Face Transformers (`sentence-transformers`)
- **LLM**: Ollama (local) or Hugging Face Inference API
- **Vector DB**: ChromaDB or Qdrant (self-hosted)
- **Framework**: LangChain.js

**Pros**: Free, no API costs, full control
**Cons**: Requires more setup, may need GPU for good performance

### Option 3: Hybrid Approach (Balanced)
- **Embeddings**: OpenAI (better quality)
- **LLM**: OpenAI GPT-3.5-turbo (cost-effective)
- **Vector DB**: MongoDB Atlas Vector Search (since you already use MongoDB)
- **Framework**: LangChain.js

**Pros**: Uses existing MongoDB, good balance
**Cons**: Requires MongoDB Atlas upgrade

## Recommended: Option 1 (OpenAI + Pinecone)

## Implementation Plan

### Phase 1: Backend Setup

#### 1.1 Install Dependencies
```bash
cd work_tracker_backend
npm install openai pinecone-client langchain @langchain/openai
# OR for open source:
npm install @langchain/community chromadb @huggingface/inference
```

#### 1.2 Environment Variables
Add to `.env`:
```
OPENAI_API_KEY=your_openai_key
PINECONE_API_KEY=your_pinecone_key
PINECONE_ENVIRONMENT=your_environment
PINECONE_INDEX_NAME=work-tracker-index
```

#### 1.3 Create RAG Service Module
**File**: `work_tracker_backend/services/ragService.js`

**Responsibilities**:
- Initialize vector database connection
- Create embeddings for documents
- Store embeddings in vector DB
- Retrieve relevant documents based on query
- Generate responses using LLM

#### 1.4 Create Data Indexing Service
**File**: `work_tracker_backend/services/dataIndexer.js`

**Responsibilities**:
- Extract data from MongoDB (Clients, Employees, Works, Payments)
- Convert to text documents with metadata
- Generate embeddings
- Store in vector database
- Handle incremental updates

#### 1.5 Create Query Processing Service
**File**: `work_tracker_backend/services/queryProcessor.js`

**Responsibilities**:
- Parse natural language queries
- Extract entities (client names, employee names, dates)
- Determine query intent (unpaid works, reports, status checks)
- Execute database queries if needed
- Format responses

### Phase 2: API Endpoints

#### 2.1 Chat/Query Endpoint
**Endpoint**: `POST /api/ai/query`
**Request**:
```json
{
  "query": "show unpaid works for client ABC",
  "context": {} // optional additional context
}
```
**Response**:
```json
{
  "answer": "Client ABC has 3 unpaid works: [details]",
  "sources": ["work_id_1", "work_id_2"],
  "confidence": 0.95
}
```

#### 2.2 Re-index Data Endpoint
**Endpoint**: `POST /api/ai/reindex`
**Purpose**: Manually trigger re-indexing of all data

#### 2.3 Get Chat History
**Endpoint**: `GET /api/ai/history`
**Purpose**: Retrieve previous queries and responses

### Phase 3: Data Indexing Strategy

#### 3.1 Document Structure
Each document in vector DB should contain:

**Client Document**:
```
Text: "Client: [name], Business: [business_name], PAN: [pan], Phone: [phone], Email: [email], Assigned Employee: [employee_name]"
Metadata: { type: "client", client_id: "...", employee_id: "..." }
```

**Work Document**:
```
Text: "Work: [description], Client: [client_name], Employee: [employee_name], Status: [status], Assigned: [date], Completed: [date], Amount: [amount], Paid: [isPaid]"
Metadata: { type: "work", work_id: "...", client_id: "...", employee_id: "...", status: "...", isPaid: boolean }
```

**Employee Document**:
```
Text: "Employee: [name], Code: [code], Designation: [designation], Email: [email], Phone: [phone]"
Metadata: { type: "employee", employee_id: "...", name: "..." }
```

#### 3.2 Indexing Triggers
- **Initial Load**: Index all existing data on first setup
- **On Create**: Index new clients, employees, works immediately
- **On Update**: Re-index updated documents
- **Scheduled**: Daily re-index for data consistency

### Phase 4: Query Processing Flow

```
1. User Query: "show unpaid works for client ABC"
   ↓
2. Extract Entities: { client: "ABC", type: "unpaid_works" }
   ↓
3. Search Vector DB: Find relevant documents about client ABC and unpaid works
   ↓
4. Retrieve from MongoDB: Get actual unpaid works for client ABC
   ↓
5. Generate Context: Format retrieved data
   ↓
6. LLM Generation: Create natural language response
   ↓
7. Return Response: Send formatted answer to frontend
```

### Phase 5: Frontend Integration

#### 5.1 Create AI Chat Component
**File**: `work_tracker_frontend/src/components/AIChat.js`

**Features**:
- Chat interface (input field + message history)
- Send queries to backend
- Display AI responses
- Show sources/references
- Loading states

#### 5.2 Add to Navigation
- Add "AI Assistant" link to navbar
- Or floating chat widget (bottom right corner)

#### 5.3 Route Configuration
Add route in `App.js`:
```javascript
<Route path="/ai-assistant" element={<AIChat />} />
```

## Detailed Implementation Steps

### Step 1: Backend - RAG Service Setup

**File**: `work_tracker_backend/services/ragService.js`
```javascript
// Pseudo-code structure:
- initializePinecone()
- createEmbeddings(text)
- storeInVectorDB(embeddings, metadata)
- searchSimilar(query, topK)
- generateResponse(query, context)
```

### Step 2: Backend - Data Indexer

**File**: `work_tracker_backend/services/dataIndexer.js`
```javascript
// Functions:
- indexAllClients()
- indexAllEmployees()
- indexAllWorks()
- indexAllPayments()
- indexSingleDocument(type, id)
- updateIndex(type, id)
- deleteFromIndex(type, id)
```

### Step 3: Backend - Query Processor

**File**: `work_tracker_backend/services/queryProcessor.js`
```javascript
// Functions:
- parseQuery(query) // Extract entities and intent
- determineIntent(query) // unpaid_works, reports, status, etc.
- executeQuery(intent, entities) // Query MongoDB
- formatResponse(data, query) // Format for LLM
- generateAnswer(context, query) // Call LLM
```

### Step 4: Backend - API Routes

**File**: `work_tracker_backend/routes/aiRoutes.js`
```javascript
// Routes:
- POST /api/ai/query
- POST /api/ai/reindex
- GET /api/ai/history
- POST /api/ai/feedback (optional - for improving responses)
```

### Step 5: Frontend - Chat Component

**File**: `work_tracker_frontend/src/components/AIChat.js`
```javascript
// Features:
- useState for messages
- useEffect for authentication check
- handleSubmit for sending queries
- Display message history
- Loading indicators
- Error handling
```

## Query Examples & Expected Responses

### Example 1: Unpaid Works
**Query**: "show unpaid works for client ABC"
**Process**:
1. Extract: client="ABC", intent="unpaid_works"
2. Search vector DB for client ABC
3. Query MongoDB: `Work.find({ clientId: clientId, isPaid: false })`
4. Generate: "Client ABC has 3 unpaid works: [list with details]"

### Example 2: Employee Reports
**Query**: "reports of worker John"
**Process**:
1. Extract: employee="John", intent="reports"
2. Search vector DB for employee John
3. Query MongoDB: `Work.find({ employeeId: employeeId }).populate('clientId')`
4. Generate: "Employee John has [X] works: [summary with status breakdown]"

### Example 3: Status Check
**Query**: "what is the status of work for client XYZ?"
**Process**:
1. Extract: client="XYZ", intent="status_check"
2. Query MongoDB: `Work.find({ clientId: clientId })`
3. Generate: "Client XYZ has [X] works: [status breakdown]"

## Database Schema Updates

### Add Chat History Collection (Optional)
```javascript
const chatHistorySchema = new mongoose.Schema({
  user_id: String,
  query: String,
  response: String,
  timestamp: Date,
  sources: [String],
  feedback: Number // 1-5 rating
});
```

## Security Considerations

1. **Authentication**: Require JWT token for all AI endpoints
2. **Rate Limiting**: Limit queries per user to prevent abuse
3. **Input Validation**: Sanitize user queries
4. **Data Privacy**: Don't expose sensitive data in responses
5. **API Key Security**: Store API keys in environment variables

## Performance Optimization

1. **Caching**: Cache common queries
2. **Batch Indexing**: Index multiple documents at once
3. **Incremental Updates**: Only re-index changed documents
4. **Async Processing**: Index in background, don't block API calls
5. **Connection Pooling**: Reuse vector DB connections

## Cost Estimation (OpenAI + Pinecone)

- **OpenAI Embeddings**: ~$0.0001 per 1K tokens
- **OpenAI GPT-3.5-turbo**: ~$0.0015 per 1K tokens
- **Pinecone**: Free tier (1 index, 100K vectors), then $70/month

**Estimated Monthly Cost** (1000 queries/day):
- Embeddings: ~$5-10
- LLM: ~$15-30
- Pinecone: $0-70
- **Total**: ~$20-110/month

## Testing Strategy

1. **Unit Tests**: Test query parsing, entity extraction
2. **Integration Tests**: Test end-to-end query flow
3. **Accuracy Tests**: Verify responses match expected results
4. **Performance Tests**: Measure response times
5. **User Testing**: Get feedback on response quality

## Deployment Considerations

1. **Environment Variables**: Set up in production
2. **Initial Indexing**: Run indexing script on deployment
3. **Monitoring**: Track API usage and costs
4. **Error Handling**: Graceful fallbacks if AI service is down
5. **Backup**: Keep vector DB backups

## Future Enhancements

1. **Multi-language Support**: Handle queries in different languages
2. **Voice Input**: Speech-to-text integration
3. **Visualizations**: Generate charts/graphs from queries
4. **Proactive Alerts**: "You have 5 unpaid works due this week"
5. **Learning**: Improve responses based on user feedback
6. **Export**: "Export this report to Excel" via AI

## Implementation Timeline

- **Week 1**: Backend setup, RAG service, data indexer
- **Week 2**: API endpoints, query processor
- **Week 3**: Frontend chat component, integration
- **Week 4**: Testing, optimization, deployment

## Files to Create/Modify

### Backend:
- `work_tracker_backend/services/ragService.js` (NEW)
- `work_tracker_backend/services/dataIndexer.js` (NEW)
- `work_tracker_backend/services/queryProcessor.js` (NEW)
- `work_tracker_backend/routes/aiRoutes.js` (NEW)
- `work_tracker_backend/index.js` (MODIFY - add routes)
- `work_tracker_backend/package.json` (MODIFY - add dependencies)

### Frontend:
- `work_tracker_frontend/src/components/AIChat.js` (NEW)
- `work_tracker_frontend/src/App.js` (MODIFY - add route)
- `work_tracker_frontend/src/components/navabar.js` (MODIFY - add link)

## Next Steps

1. Choose technology stack (recommend Option 1)
2. Set up API keys and accounts
3. Install dependencies
4. Implement backend services
5. Create API endpoints
6. Build frontend component
7. Test and iterate
8. Deploy

---

**Note**: This plan provides a comprehensive roadmap. Start with Phase 1 and iterate based on your specific needs and constraints.
