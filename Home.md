# Welcome to langgraph-checkpoint-neo4j-js Wiki

> Your guide to using Neo4j checkpoint persistence with LangGraph.js

## Quick Links

- **[Installation Guide](Installation-Guide)** - Get up and running
- **[Graph Model](Graph-Model)** - Understand the Neo4j structure
- **[API Reference](API-Reference)** - Complete API documentation
- **[Examples](Examples)** - Real-world usage examples
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Migration Guide](Migration-Guide)** - From SQLite/Postgres/Redis

## What is this?

This package provides **persistent checkpoint storage** for LangGraph agents using Neo4j as the backend. It allows your agents to remember conversations across restarts and supports branching time-travel.

## Quick Start

```typescript
import { Neo4jSaver } from "@langchain/langgraph-checkpoint-neo4j";

const checkpointer = Neo4jSaver.fromConnString({
  uri: "bolt://localhost:7687",
  user: "neo4j",
  password: "your-password",
});

await checkpointer.setup();
// Use with your LangGraph agents...
```

## Features

- 💾 **Persistent Memory** - Conversations survive restarts
- 🌳 **Graph-Native** - Leverages Neo4j relationships
- 🔀 **Time-Travel** - Branch conversations from any point
- 🎯 **TypeScript** - Full type definitions included
- 📦 **Compatible** - Works with @langchain/langgraph-checkpoint

## Documentation Structure

### Getting Started
1. [Installation Guide](Installation-Guide) - Prerequisites and setup
2. [Quick Start](Quick-Start) - Your first checkpoint
3. [Basic Usage](Basic-Usage) - Common patterns

### Core Concepts
4. [Graph Model](Graph-Model) - How data is stored
5. [Branching](Branching) - Time-travel conversations
6. [Serialization](Serialization) - How state is saved

### Advanced
7. [API Reference](API-Reference) - Complete method documentation
8. [Performance](Performance) - Optimization tips
9. [Custom Extensions](Custom-Extensions) - Extending the base class

### Integration
10. [Examples](Examples) - Real-world applications
11. [Migration Guide](Migration-Guide) - Switching from other checkpointers
12. [Troubleshooting](Troubleshooting) - Common issues

## Need Help?

- **Questions?** Ask in [Discussions](https://github.com/OthmanAdi/langgraph-checkpoint-neo4j-js/discussions)
- **Found a bug?** [Open an issue](https://github.com/OthmanAdi/langgraph-checkpoint-neo4j-js/issues)
- **Want to contribute?** See [CONTRIBUTING.md](https://github.com/OthmanAdi/langgraph-checkpoint-neo4j-js/blob/master/CONTRIBUTING.md)

## Project Status

**v0.1.0 - Early Release**

✅ Core functionality complete
⚠️ Test coverage minimal (help wanted!)
🤝 Open to contributors

We're honest about where we are and welcome your help to make this better!

---

**Maintainer:** Ahmad Othman Adi
**License:** MIT
**Source:** https://github.com/OthmanAdi/langgraph-checkpoint-neo4j-js
