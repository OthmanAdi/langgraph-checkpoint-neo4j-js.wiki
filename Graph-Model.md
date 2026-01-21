## Overview

The checkpoint saver uses Neo4j's graph structure to store LangGraph agent state. Instead of tables, we use **nodes and relationships** to represent conversations.

## Visual Representation

```
(:Thread)─[:HAS_CHECKPOINT]→(:Checkpoint)─[:PREVIOUS]→(:Checkpoint)
    │                           │
    │                           ├─[:HAS_CHANNEL]→(:ChannelState)
    │                           └─[:HAS_WRITE]→(:PendingWrite)
    │
    └─[:HAS_BRANCH]→(:Branch)─[:HEAD]→(:Checkpoint)
                         │
                         └─[:ON_BRANCH]→(:Checkpoint)
```

## Node Types

### Thread
Represents a conversation or session.

**Properties:**
- `thread_id` - Unique identifier (e.g., "user-123")
- `checkpoint_ns` - Namespace (usually empty string)

**Example:**
```cypher
(t:Thread {
  thread_id: "user-123",
  checkpoint_ns: ""
})
```

### Checkpoint
A point-in-time snapshot of agent state.

**Properties:**
- `checkpoint_id` - UUID v6
- `type` - "json" or "serde"
- `checkpoint` - Serialized state
- `metadata` - Step info, source, etc.
- `created_at` - Timestamp

**Example:**
```cypher
(c:Checkpoint {
  checkpoint_id: "01H8X...",
  type: "serde",
  checkpoint: "{...}",
  metadata: "{...}",
  created_at: datetime()
})
```

### ChannelState
Stores values for each agent channel.

**Properties:**
- `channel` - Channel name (e.g., "messages")
- `version` - Version string
- `type` - "json" or "serde"
- `blob` - Serialized value

**Example:**
```cypher
(cs:ChannelState {
  channel: "messages",
  version: "1.0",
  type: "serde",
  blob: "{...}"
})
```

### PendingWrite
Pending operations (for fault tolerance).

**Properties:**
- `task_id` - Task identifier
- `task_path` - Task path
- `idx` - Order index
- `channel` - Target channel
- `type` - "json" or "serde"
- `blob` - Serialized value

### Branch
Represents a conversation fork (time-travel).

**Properties:**
- `branch_id` - UUID
- `name` - Branch name (e.g., "main", "experiment-1")
- `created_at` - Timestamp
- `fork_point_id` - Checkpoint where branch started

## Relationships

### HAS_CHECKPOINT
Links a thread to its checkpoints.

```cypher
(Thread)-[:HAS_CHECKPOINT]->(Checkpoint)
```

### PREVIOUS
Forms the checkpoint history chain.

```cypher
(Checkpoint)-[:PREVIOUS]->(ParentCheckpoint)
```

This creates a linked list: newest ← older ← oldest

### HAS_CHANNEL
Links checkpoint to its channel states.

```cypher
(Checkpoint)-[:HAS_CHANNEL]->(ChannelState)
```

Multiple channels per checkpoint (messages, config, etc.)

### HAS_WRITE
Links checkpoint to pending writes.

```cypher
(Checkpoint)-[:HAS_WRITE]->(PendingWrite)
```

### HAS_BRANCH
Thread owns branches.

```cypher
(Thread)-[:HAS_BRANCH]->(Branch)
```

### ACTIVE_BRANCH
Points to currently active branch.

```cypher
(Thread)-[:ACTIVE_BRANCH]->(Branch)
```

Only one active branch per thread.

### HEAD
Branch points to its latest checkpoint.

```cypher
(Branch)-[:HEAD]->(Checkpoint)
```

### ON_BRANCH
Checkpoint belongs to a branch.

```cypher
(Checkpoint)-[:ON_BRANCH]->(Branch)
```

## Complete Example

Here's what a conversation with 3 messages looks like:

```cypher
// Thread
(t:Thread {thread_id: "user-123"})

// Main branch
(t)-[:HAS_BRANCH]->(b:Branch {name: "main"})
(t)-[:ACTIVE_BRANCH]->(b)

// Checkpoints (3 messages = 3 checkpoints)
(t)-[:HAS_CHECKPOINT]->(c1:Checkpoint)
(t)-[:HAS_CHECKPOINT]->(c2:Checkpoint)
(t)-[:HAS_CHECKPOINT]->(c3:Checkpoint)

// Checkpoint chain
(c3)-[:PREVIOUS]->(c2)-[:PREVIOUS]->(c1)

// Branch points to latest
(b)-[:HEAD]->(c3)

// Each checkpoint has channel states
(c1)-[:HAS_CHANNEL]->(cs1:ChannelState {channel: "messages"})
(c2)-[:HAS_CHANNEL]->(cs2:ChannelState {channel: "messages"})
(c3)-[:HAS_CHANNEL]->(cs3:ChannelState {channel: "messages"})
```

## Querying in Neo4j Browser

### View all threads
```cypher
MATCH (t:Thread)
RETURN t
```

### View conversation history
```cypher
MATCH (t:Thread {thread_id: "user-123"})-[:HAS_CHECKPOINT]->(c:Checkpoint)
RETURN c
ORDER BY c.created_at DESC
```

### View checkpoint chain
```cypher
MATCH path = (latest:Checkpoint)-[:PREVIOUS*]->(oldest:Checkpoint)
WHERE NOT (latest)<-[:PREVIOUS]-()
RETURN path
```

### View branches
```cypher
MATCH (t:Thread {thread_id: "user-123"})-[:HAS_BRANCH]->(b:Branch)
OPTIONAL MATCH (b)-[:HEAD]->(head:Checkpoint)
RETURN b.name, head.checkpoint_id
```

## Why This Structure?

### Advantages
- **Efficient traversal** - Follow PREVIOUS chain backward
- **Visual debugging** - See conversation flow in Neo4j Browser
- **Flexible branching** - Fork from any point
- **Natural fit** - Conversations are inherently graph-like

### Trade-offs
- More complex than flat tables
- Requires Neo4j knowledge
- Network latency vs local SQLite

## Schema Management

The `setup()` method creates:

### Constraints
- Thread uniqueness on (thread_id, checkpoint_ns)
- Checkpoint uniqueness on checkpoint_id
- ChannelState uniqueness on (channel, version)
- Branch uniqueness on branch_id

### Indexes
- checkpoint_id (for fast lookups)
- created_at (for time-based queries)
- branch name (for branch lookups)

## Next Steps

- [Branching](Branching) - How time-travel works
- [API Reference](API-Reference) - Complete method docs
- [Examples](Examples) - See it in action

---

**Questions?** Ask in [Q&A Discussions](https://github.com/OthmanAdi/langgraph-checkpoint-neo4j-js/discussions/categories/q-a)
