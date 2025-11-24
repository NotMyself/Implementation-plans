# Complex Example: RAG Pipeline Implementation

This example demonstrates handling a complex, multi-component implementation with proper assumption validation and AI delegation.

## Implement RAG Pipeline for Document Q&A

### Clarifying Questions

Before proceeding, need to understand:

1. **Document Sources**
   - What types of documents (PDF, DOCX, TXT)?
   - Where are documents stored (Azure Blob, SharePoint, file system)?
   - Document volume (100s? 1000s? millions?)?
   - Update frequency (static, hourly, real-time)?

2. **Search Requirements**
   - Semantic search only, or hybrid (keyword + semantic)?
   - Response time requirements (<1s, <5s, doesn't matter)?
   - Concurrent user load expectations?

3. **Infrastructure**
   - Azure subscription available with what tier?
   - Budget constraints for Azure AI Search, OpenAI API?
   - Existing Azure resources we can leverage?

4. **Integration**
   - Standalone app or integrate with existing system?
   - Authentication requirements (Entra ID, API keys)?
   - Existing APIs we need to maintain compatibility with?

**Assumption**: For this example, assuming:
- PDFs stored in Azure Blob Storage
- ~1000 documents, updated daily
- Azure subscription with Standard tier available
- Standalone web API with Entra ID auth
- Budget approved for OpenAI GPT-4 + embeddings

### Verification Steps

1. **Verify Azure AI Search tier capabilities**
   ```powershell
   az search service show --name <search-service> --resource-group <rg> --query "sku.name"
   ```
   - Confirm tier supports semantic ranking (requires Standard or higher)
   - Check current document count limits

2. **Verify OpenAI API access**
   ```powershell
   az cognitiveservices account show --name <openai-resource> --resource-group <rg>
   ```
   - Confirm deployment exists for text-embedding-ada-002
   - Confirm deployment exists for gpt-4
   - Check quota/rate limits

3. **Test blob storage access**
   ```powershell
   az storage blob list --account-name <storage> --container-name documents --auth-mode login
   ```
   - Verify managed identity has read access
   - Check container exists and has documents

### Implementation

#### Phase 1: Document Ingestion Pipeline

1. **Have AI create document processor service**
   - File: `src/Services/DocumentProcessor.cs`
   - Extract text from PDFs using Azure.AI.DocumentIntelligence
   - Chunk documents into ~500 token segments with 50 token overlap
   - Preserve document metadata (filename, upload date, source)
   - Follow pattern from existing `FileProcessingService.cs`

2. **Review chunking strategy for:**
   - Chunk size appropriate for context window
   - Overlap prevents context loss at boundaries
   - Metadata includes enough for source attribution

3. **Have AI create embedding generation service**
   - File: `src/Services/EmbeddingService.cs`
   - Use Azure.AI.OpenAI client (already in project)
   - Batch embeddings (max 16 per request per API limits)
   - Include retry logic with exponential backoff
   - Reference: `AzureOpenAIClient.cs` for client configuration

4. **Have AI create Azure AI Search indexer**
   - File: `src/Services/SearchIndexService.cs`
   - Define index schema:
     - `id`: unique identifier
     - `content`: searchable text field
     - `contentVector`: vector field (1536 dimensions for ada-002)
     - `documentName`, `chunkIndex`, `uploadDate`: filterable metadata
   - Configure semantic configuration for hybrid search
   - Use Microsoft.Azure.Search.Documents SDK (check version compatibility with .NET 10)

5. **Review index schema for:**
   - Vector field dimensionality matches embedding model
   - Metadata fields support expected filtering scenarios
   - Semantic configuration includes appropriate fields

6. **🚨 Verify: Azure AI Search semantic ranking enabled**
   - Check via portal or API that service tier supports it
   - If not available, plan fallback to vector-only search

7. **Have AI create ingestion orchestrator**
   - File: `src/Services/IngestionOrchestrator.cs`
   - Workflow:
     - Monitor blob storage for new documents
     - Process document → chunks
     - Generate embeddings for chunks
     - Upsert to search index
   - Use Azure Functions timer trigger (separate project)
   - Include error handling and dead letter queue

8. **Manually test ingestion pipeline:**
   - Upload test PDF to blob storage
   - Verify chunking produces reasonable segments
   - Check embeddings generated successfully
   - Confirm documents appear in search index

#### Phase 2: RAG Query Pipeline

1. **Have AI create query service**
   - File: `src/Services/RagQueryService.cs`
   - Process:
     - Accept user query
     - Generate embedding for query
     - Execute hybrid search (vector + keyword)
     - Retrieve top-k relevant chunks (k=5 default, configurable)
     - Construct prompt with retrieved context
     - Call GPT-4 for response generation
   - Return response + source citations

2. **Review prompt construction for:**
   - Context length doesn't exceed GPT-4 limit
   - Sources properly attributed in response
   - System prompt guides accurate, grounded responses
   - Handles "I don't know" when context insufficient

3. **Have AI implement result caching**
   - File: `src/Services/QueryCache.cs`
   - Use Redis (connection string in appsettings.json)
   - Cache key: hash of query text
   - TTL: 1 hour
   - Fall back to direct query if Redis unavailable

4. **Have AI create API controller**
   - File: `src/Controllers/DocumentQAController.cs`
   - POST /api/qa/query endpoint
   - Input: `{ "query": "string", "maxResults": 5 }`
   - Output: `{ "answer": "string", "sources": [...], "confidence": 0.95 }`
   - Require Entra ID authentication
   - Follow existing API patterns in project

5. **Have AI create integration tests**
   - File: `tests/Integration/RagPipelineTests.cs`
   - Test scenarios:
     - Query with known answer in test documents
     - Query with no relevant documents
     - Query with ambiguous intent
     - Concurrent query load (10 simultaneous)
   - Use test fixtures with pre-indexed sample documents

6. **Manually verify:**
   - Test queries return accurate, grounded responses
   - Sources are correctly attributed
   - Performance meets <5s requirement
   - Caching reduces redundant API calls

#### Phase 3: Monitoring & Observability

1. **Have AI add Application Insights instrumentation**
   - Track custom metrics:
     - Query latency (search, embedding, LLM)
     - Cache hit rate
     - Document processing time
     - Error rates by component
   - Use existing ILogger and telemetry patterns

2. **Have AI create health check endpoints**
   - File: `src/Health/RagHealthCheck.cs`
   - Check:
     - Azure AI Search connectivity
     - OpenAI API availability
     - Redis cache status
     - Blob storage access
   - Add to `/health` endpoint

3. **Manually configure alerts:**
   - Query latency > 10s
   - Error rate > 5%
   - Cache failure rate > 20%

### Dependencies

- **Before Phase 2**: Phase 1 must complete (need indexed documents)
- **Phase 3**: Can run parallel with Phase 2 testing

### 🚨 Unvalidated Assumptions

- **Chunk size 500 tokens**: May need tuning based on document structure
  - Verify with sample documents during Phase 1 step 8

- **Top-k=5 retrieval**: May need adjustment based on accuracy testing
  - Monitor during Phase 2 testing, adjust if precision suffers

- **Redis availability**: Fallback to no caching if Redis provisioning delayed
  - Can complete Phase 2 without caching, add later

- **Semantic search support**: If tier doesn't support, fall back to vector-only
  - Verified in step 6

### Acceptance Criteria

- [ ] 1000 test documents successfully ingested and searchable
- [ ] Query returns response in <5 seconds average
- [ ] Response accuracy validated on 20 test questions (>80% correct)
- [ ] Sources properly attributed in all responses
- [ ] Health checks pass for all dependencies
- [ ] Caching reduces repeated query latency by >50%

---

## Why This Plan Works for Complex Implementation

### ✅ Asks Clarifying Questions First
Doesn't assume:
- Document types
- Storage location
- Scale requirements
- Budget constraints

### ✅ Validates Critical Assumptions
Checks before committing:
- Azure tier capabilities
- API availability
- Access permissions
- Service quotas

### ✅ Flags Uncertain Assumptions
Explicitly calls out:
- Chunk size may need tuning
- Top-k may need adjustment
- Redis may not be ready
- Semantic search may not be available

### ✅ Clear AI Delegation for Each Step
Specifies:
- What file to create/modify
- What libraries/patterns to use
- Expected functionality
- Reference implementations

### ✅ Human Review at Critical Points
Identifies manual verification for:
- Chunking quality (affects response quality)
- Prompt construction (affects accuracy)
- Performance testing (affects user experience)
- Accuracy validation (core requirement)

### ✅ Incremental Phases
Breaks into logical components:
1. Ingestion (can test independently)
2. Query (depends on ingestion)
3. Monitoring (can be parallel)

### ✅ Realistic Complexity
Acknowledges this is multi-day work:
- Multiple services to create
- External dependencies to configure
- Testing and tuning required

But still concise - ~600 words of actionable steps, not a novel.

### ✅ No Fake Timelines
Provides sequence and dependencies, not:
- "Week 1-2: Ingestion"
- "Week 3-4: Query"
- Etc.

### ✅ Practical Acceptance Criteria
Defines success clearly:
- Specific metrics (<5s latency)
- Quantified quality (>80% accuracy)
- Concrete evidence (20 test questions)

This plan could realistically be executed in 2-3 days by Bobby working with AI agents.
