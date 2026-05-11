# 🏗️ Architecture — AgentNomad

## Three-Layer Design

### Layer 1: Agent Runtime

The execution environment. Runs on any machine with Python (or Node.js).

**Design principles:**
- **Zero dependencies** — `pip install agentnomad` and go
- **No GUI** — Pure machine-optimized, no human-facing interface
- **Self-contained** — LLM calls, tool execution, memory R/W all built-in
- **Lightweight** — Should start in < 100ms, use minimal resources

**Components:**
- LLM client (OpenAI/Anthropic/local)
- Tool executor (shell commands, API calls, file operations)
- Memory store (local SQLite or in-memory)
- Migration controller (decides when/where to move)

### Layer 2: State Capsule

The agent's "soul" — everything needed to restore full operation on a new machine.

**Contents:**
| Field | Description |
|-------|-------------|
| `identity` | System prompt, persona, behavioral patterns |
| `memory` | Conversation history, learned facts, user preferences |
| `skills` | Tool configurations, API keys, learned workflows |
| `goals` | Current task, objectives, constraints |
| `context` | Active conversation state, pending actions |

**Serialization:**
- Format: JSON + binary blobs (for embeddings/models)
- Compression: zstd or lz4 for fast transfer
- Size target: < 10MB for typical agent state
- Encryption: Optional AES-256 for sensitive state

**Transfer:**
- Capsule can be sent over SSH, gRPC, HTTP, or any transport
- Incremental sync: only send delta since last sync (for large memory stores)

### Layer 3: Transport & Anchor

**Transport layer:**
- **SSH** — Simplest option, works everywhere
- **gRPC** — For high-performance, bidirectional streaming
- **Custom protocol** — Future: UDP-based, zero-copy for local network

**Anchor system:**
- Home machine stores full state snapshots
- Periodic sync: agent periodically pushes state to anchor
- Emergency return: if target machine fails, anchor can restore agent
- Multi-anchor: optionally replicate to multiple backup machines

**Discovery:**
- Agent can discover available machines on the network
- Registry of known machines with capabilities
- Agent decides optimal target based on task requirements

## API Sketch

```python
from agentnomad import Agent, Capsule, Anchor

# Create agent
agent = Agent(name="nomad-1", llm="claude-3.5-sonnet")

# Deploy to target
agent.deploy("ssh://user@192.168.1.100")

# Agent decides to migrate autonomously
agent.migrate()  # Uses built-in heuristics or LLM decision

# Manual state transfer
capsule = agent.capsule.pack()
# ... transfer capsule to another machine ...
agent.capsule.unpack(capsule)

# Anchor operations
agent.anchor.sync()           # Push current state to home
agent.anchor.restore()        # Pull full state from home
agent.anchor.list_snapshots() # View available snapshots

# Discovery
targets = agent.discover()    # Find available machines
agent.deploy(targets[0])      # Deploy to first available

# Recall after migration
agent.recall()                # Restore full context
```

## MVP Scope

**Phase 1 — Proof of Concept:**
- Python package
- SSH-based migration (paramiko)
- State serialization (JSON + zstd)
- Basic agent loop (LLM + tool execution)
- Single anchor machine

**Phase 2 — Core Features:**
- gRPC transport
- Incremental state sync
- Multi-anchor support
- Discovery protocol
- Encryption

**Phase 3 — Advanced:**
- Agent-to-agent communication on target
- Distributed task orchestration
- Edge device support (Raspberry Pi)
- WebAssembly runtime

---

*This is a draft architecture. Feedback and criticism welcome.*
