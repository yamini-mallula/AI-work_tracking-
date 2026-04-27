# RAG Integration - Quick Start Checklist

## Prerequisites Setup

- [ ] **OpenAI Account**: Sign up at https://platform.openai.com
  - Get API key from https://platform.openai.com/api-keys
  - Add credits to your account ($5-10 minimum recommended)

- [ ] **Pinecone Account**: Sign up at https://www.pinecone.io
  - Create a free account (100K vectors free)
  - Create an index named `work-tracker-index`
  - Get API key from dashboard

- [ ] **Environment Variables**: Add to `work_tracker_backend/.env`
  ```
  OPENAI_API_KEY=sk-...
  PINECONE_API_KEY=...
  PINECONE_ENVIRONMENT=us-east-1-aws (or your region)
  PINECONE_INDEX_NAME=work-tracker-index
  ```

## Installation Steps

### Step 1: Install Dependencies
```bash
cd work_tracker_backend
npm install openai @pinecone-database/pinecone
```

### Step 2: Create Service Files
Create these files in `work_tracker_backend/services/`:
- [ ] `ragService.js` - Core RAG functionality
- [ ] `dataIndexer.js` - Data indexing service
- [ ] `queryProcessor.js` - Query processing logic

### Step 3: Create API Routes
- [ ] Create `work_tracker_backend/routes/aiRoutes.js`
- [ ] Add route to `index.js`: `app.use('/api/ai', require('./routes/aiRoutes'))`

### Step 4: Frontend Component
- [ ] Create `work_tracker_frontend/src/components/AIChat.js`
- [ ] Add route in `App.js`: `<Route path="/ai-assistant" element={<AIChat />} />`
- [ ] Add link to navbar

## Testing Steps

1. [ ] **Initial Indexing**: 
   - Call `POST /api/ai/reindex` to index all existing data
   - Verify in Pinecone dashboard that vectors are created

2. [ ] **Test Queries**:
   - "show unpaid works for client [name]"
   - "reports of worker [name]"
   - "what is the status of work for client [name]"

3. [ ] **Verify Responses**:
   - Check that answers are accurate
   - Verify sources are returned
   - Test error handling

## Common Issues & Solutions

### Issue: "API key not found"
**Solution**: Check `.env` file exists and has correct variable names

### Issue: "Pinecone index not found"
**Solution**: Create index in Pinecone dashboard first, ensure name matches

### Issue: "No results found"
**Solution**: Run re-index endpoint to populate vector database

### Issue: "Slow responses"
**Solution**: 
- Reduce `topK` parameter in search
- Use GPT-3.5-turbo instead of GPT-4
- Cache common queries

## Cost Monitoring

- Monitor OpenAI usage: https://platform.openai.com/usage
- Monitor Pinecone usage: Pinecone dashboard
- Set up billing alerts if needed

## Next Steps After Basic Setup

1. [ ] Add authentication middleware to AI routes
2. [ ] Implement query caching
3. [ ] Add chat history storage
4. [ ] Improve entity extraction (use NER model)
5. [ ] Add user feedback mechanism
6. [ ] Optimize indexing (incremental updates)

## Example Queries to Test

```
✅ "show unpaid works for client ABC"
✅ "reports of worker John"
✅ "what is the status of work for client XYZ"
✅ "how many completed works does employee John have"
✅ "list all clients assigned to employee Smith"
✅ "show all pending documents"
✅ "what is the total amount of unpaid bills"
```

## Support Resources

- OpenAI Docs: https://platform.openai.com/docs
- Pinecone Docs: https://docs.pinecone.io
- LangChain.js: https://js.langchain.com (optional, for advanced features)

---

**Estimated Time**: 4-6 hours for basic implementation
**Difficulty**: Intermediate
**Cost**: ~$20-50/month for moderate usage
