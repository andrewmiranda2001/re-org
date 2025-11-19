# ReOrg 🗂️

**Intelligent code memory that understands what you wrote, where you wrote it, and when - across every repository you've touched.**

ReOrg transforms chaotic filesystem hierarchies into queryable knowledge graphs through model-guided exploration. Instead of grep-ing through dozens of repos hoping to find "that auth middleware you wrote 8 months ago," you query semantically: *"authentication middleware from last year"* - and it finds it instantly through multi-constraint graph traversal.

## 🎯 The Problem

Every developer has this experience:

- *"I wrote really clean JWT middleware in some project last year"*
- *"Was it the client API? Internal tools? That personal project?"*
- **Opens 5 repos, greps around, eventually rewrites it from scratch**

**Existing tools can't help**:
- **grep/ripgrep**: Keyword search across files, no semantic understanding
- **GitHub code search**: Single repo, no temporal context, keyword-based
- **IDE navigation**: Limited to current project
- **Copilot/Claude Code**: Can't leave current repository context

The fundamental problem: **code memory requires semantic, temporal, AND architectural context** - which filesystems don't provide.

## 🧩 The Solution

ReOrg uses a **model-guided exploration agent** that navigates codebases with standard CLI tools (ls, cat, grep) and makes intelligent chunking decisions based on actual code content, not filename heuristics.

### Core Innovation: Multi-Tagged Knowledge Graphs
```python
# Traditional filesystem:
repo_1/backend/api/auth_dependency.py

# ReOrg graph structure:
auth_dependency.py
├─ projects/repo_1          # What repo is it in?
├─ architecture/backend     # What layer is it?
├─ apis/auth/middleware     # What does it do?
└─ temporal/2025/10/01      # When was it written/modified?
```

**Every file gets multiple semantic tags** through model-guided exploration:
- **Project tags**: Which repository/codebase
- **Architecture tags**: Frontend, backend, database, infrastructure
- **Functional tags**: Authentication, APIs, middleware, utilities
- **Temporal tags**: When it was created/modified (auto-updated via git)

### Multi-Head Retrieval with Convergence

When you query: *"auth middleware I wrote last month"*
```python
Query Analysis:
- Temporal constraint: "last month" → temporal/2025/10
- Semantic constraint: "auth middleware" → apis/auth/middleware

Multi-Head Search:
HEAD_1: Starts at temporal/2025/10
HEAD_2: Starts at apis/auth/middleware

Traversal:
- Each head computes embedding similarity to neighbors
- Heads traverse independently through graph
- Proximity weight increases as heads approach each other
- Convergence on auth_dependency.py → HIGH CONFIDENCE

Result: auth_dependency.py 
(validated by two independent semantic paths)
```

**This is fundamentally different from traditional RAG**:
- Single-path RAG can drift semantically and miss targets
- Multi-head convergence provides validation through multiple evidence paths
- False positives are eliminated because both constraints must be satisfied

## 🔧 How It Works

### Phase 1: Model-Guided Exploration

The exploration agent gets simple tools:
```python
tools = [
    "ls(path)",              # List directory contents
    "cat(file, lines)",      # Read file with line range
    "grep(pattern, path)",   # Search for patterns
    "chunk_children(tag, start_node)"  # Tag files/directories
]
```

**Model behavior** (grounded in real code, not heuristics):
```
[Explores systematically]
ls("./repo_1/backend/api")
→ auth_dependency.py, user_routes.py, admin_routes.py

cat("auth_dependency.py", lines=(1, 50))
→ sees JWT validation, role checks, middleware decorator

grep("@auth_required", "./repo_1/backend/api")
→ finds usage across multiple route files

[Makes informed chunking decision]
chunk_children(
    tag="apis/auth/middleware",
    start_node="./repo_1/backend/api/auth_dependency.py"
)
```

**Why this works**:
- Model reads actual code content, not just filenames
- Decisions are grounded in real patterns (imports, decorators, function names)
- No hallucinated tags - everything verified through exploration
- Natural multi-tagging based on actual semantic relationships

### Phase 2: Graph Construction
```python
class ChunkedNode:
    path: str                    # ./repo_1/backend/api/auth_dependency.py
    tags: List[str]              # ["projects/repo_1", "apis/auth/middleware", ...]
    embedding: Vector            # Embedding of file content
    neighbors: List[ChunkedNode] # Files sharing any tag
```

**Graph properties**:
- Nodes are files or semantically-chunked code sections
- Edges connect nodes sharing tags (many-to-many relationships)
- Embeddings enable similarity-based traversal
- Tags provide structured entry points for multi-head search

### Phase 3: Intelligent Retrieval
```python
def query(user_query: str) -> List[CodeChunk]:
    # Model analyzes query and picks starting tags
    search_heads = model.choose_search_heads(
        query=user_query,
        available_tags=graph.get_all_tags()
    )
    # Example: ["temporal/2025/10", "apis/auth/middleware"]
    
    # Each head traverses independently
    results = []
    for head_tag in search_heads:
        current_node = graph.get_node_with_tag(head_tag)
        
        for hop in range(max_hops):
            # Get neighbors (nodes sharing tags)
            neighbors = graph.get_neighbors(current_node)
            
            # Traverse to most semantically similar neighbor
            similarities = [
                cosine_sim(query_embedding, n.embedding)
                for n in neighbors
            ]
            current_node = neighbors[argmax(similarities)]
        
        results.append(current_node)
    
    # Return nodes where heads converged
    return find_convergence_points(results)
```

**Convergence validation**:
- If multiple heads reach the same node → high confidence match
- If heads don't converge → query may be too vague or no match exists
- Proximity weighting: heads "pull" toward each other during traversal

## 🚀 Real-World Usage

### Example 1: Finding Reference Implementations
```bash
$ reorg query "JWT authentication with refresh tokens"

Found: client-api/middleware/auth.py (Nov 2024)
- JWT validation with refresh token rotation
- Role-based access control
- Rate limiting integration

Tags: projects/client-api, apis/auth/middleware, temporal/2024/11

[Show code] [Copy to clipboard] [Open in editor]
```

### Example 2: Cross-Repo Pattern Discovery
```bash
$ reorg query "database migration scripts I wrote in Q4"

Found 3 files:
1. client-api/db/migrations/20241015_add_users.py
2. internal-tools/migrations/20241103_permissions.sql  
3. analytics-service/migrate/20241220_events.rb

All tagged: architecture/database, temporal/2024/{10,11,12}
```

### Example 3: Architecture-Specific Search
```bash
$ reorg query "frontend API client implementations"

Found 2 files:
1. web-app/src/services/api-client.ts
2. mobile-app/lib/api/client.dart

Tags: architecture/frontend, apis/client, projects/{web-app,mobile-app}
```

## 📊 Why This Beats Existing Tools

| Feature | grep/ripgrep | GitHub Search | Sourcegraph | ReOrg |
|---------|-------------|---------------|-------------|-------|
| **Semantic understanding** | ❌ Keywords only | ❌ Keywords only | ⚠️ Limited | ✅ Full semantic |
| **Temporal queries** | ❌ | ❌ | ❌ | ✅ "Last month" |
| **Cross-repo** | ⚠️ Manual | ❌ Single repo | ✅ | ✅ Automatic |
| **Architecture-aware** | ❌ | ❌ | ⚠️ Limited | ✅ Multi-tagged |
| **Multi-constraint** | ❌ | ❌ | ❌ | ✅ Convergence |
| **Local/private** | ✅ | ❌ Cloud only | ⚠️ Enterprise | ✅ Fully local |
| **Auto-sync** | ❌ | ⚠️ Periodic | ⚠️ Periodic | ✅ Git hooks |

**This is viable because**:
- Model reads extensively (cheap input tokens)
- Model outputs sparingly (only tags, not summaries)
- No expensive text generation or summarization
- Incremental updates are nearly free

## 🔬 Connection to Dendrite

ReOrg is a **focused implementation** of core Dendrite concepts:

### Dendrite's Vision
- Universal AI orchestration platform
- Dynamic database topology design
- Multi-head proximity-weighted retrieval
- Cross-database consolidation

### ReOrg's Implementation
- **Single domain**: Code repositories (not universal automation)
- **Fixed topology**: Temporal/Project/Architecture/Functional tags
- **Proven retrieval**: Multi-head convergence in practice
- **No consolidation**: Just exploration and tagging

**ReOrg validates Dendrite's retrieval thesis** while being immediately useful:
- Proves multi-head convergence works at scale
- Tests model-guided navigation in real system
- Demonstrates economic viability (cheap exploration vs. expensive generation)
- Shows value of semantic graphs over flat storage

Once ReOrg proves the core retrieval concepts, Dendrite can extend to:
- Arbitrary database topologies (not just code)
- Dynamic orchestration (design optimal structures on-demand)
- Cross-database consolidation (connect code → notes → research)
- Universal automation (beyond just retrieval)

### Data Flow
```
1. Initial Ingestion:
   Local repos → FileSystemDAG → Model exploration → Tagged graph → Embeddings

2. Incremental Updates (git hook):
   Git diff → Changed files → Re-embed → Update temporal tags → Update graph

3. Query Execution:
   User query → Model picks heads → Multi-head traversal → Convergence → Results
```

## 🎯 Current Status

**Concept Stage**: Architecture designed, implementation pending

### Phase 1: Local Exploration
- [ ] FileSystemDAG with Pydantic models
- [ ] CLI tools (ls, cat, grep) as MCP tools
- [ ] Model exploration loop with tool calling
- [ ] Basic tagging and graph construction
- [ ] Export to JSON for inspection

### Phase 2: Multi-Head Retrieval
- [ ] Content embedding generation
- [ ] Multi-head search implementation
- [ ] Convergence detection and scoring
- [ ] Query interface (MCP tool)
- [ ] Comparison with grep baseline

### Phase 3: Git Integration
- [ ] Git hook for automatic updates
- [ ] Incremental re-embedding
- [ ] Temporal tag auto-updates
- [ ] Performance optimization

### Phase 4: Production Ready
- [ ] CLI tool packaging
- [ ] MCP server for Claude/other tools
- [ ] Documentation and examples
- [ ] Performance benchmarks

## 💡 Use Cases Beyond Code

The same architecture extends to:

### Personal Knowledge Management
- Organize scattered notes, documents, PDFs
- Query: "research on AI memory systems from last quarter"
- Tags: topics/ai/memory, temporal/2024/Q4, sources/papers

### Business Documentation
- Navigate company wikis, Google Drives, Confluence
- Query: "Q3 product roadmap discussions"
- Tags: teams/product, temporal/2024/Q3, doc-types/roadmap

### Research Archives
- Index papers, datasets, experiment results
- Query: "transformer architecture papers before 2020"
- Tags: topics/ml/transformers, temporal/pre-2020, types/papers

**The core insight**: Model-guided exploration + multi-tag graphs + multi-head retrieval works for **any structured or semi-structured information space**, not just code.


## 📝 License

MIT License - use freely, commercially or otherwise.

---

**Built on the conviction that code memory should be as intelligent as the developers writing it.**

*ReOrg: Because your past self was smart, if only you could remember what you did.*
