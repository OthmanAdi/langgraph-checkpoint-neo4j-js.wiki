## Prerequisites

Before installing, make sure you have:

### Required
- **Node.js** ≥ 18.0.0
- **Neo4j** ≥ 5.0 (local or cloud)
- **npm** or **bun** package manager

### Neo4j Setup Options

#### Option 1: Neo4j Desktop (Easiest)
1. Download [Neo4j Desktop](https://neo4j.com/download/)
2. Create a new database
3. Start it (default: `bolt://localhost:7687`)
4. Note your username/password

#### Option 2: Neo4j Aura (Cloud)
1. Sign up at [Neo4j Aura](https://neo4j.com/cloud/aura/)
2. Create a free instance
3. Download connection credentials
4. Use the provided URI (starts with `neo4j+s://`)

#### Option 3: Docker
```bash
docker run \
  --name neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/your-password \
  neo4j:5.0
```

## Installation

### Using npm
```bash
npm install @langchain/langgraph-checkpoint-neo4j neo4j-driver
```

### Using bun (Recommended)
```bash
bun add @langchain/langgraph-checkpoint-neo4j neo4j-driver
```

### Install from GitHub (Latest)
```bash
npm install OthmanAdi/langgraph-checkpoint-neo4j-js
```

## Verify Installation

Create a test file `test-checkpoint.ts`:

```typescript
import { Neo4jSaver } from "@langchain/langgraph-checkpoint-neo4j";

const checkpointer = Neo4jSaver.fromConnString({
  uri: "bolt://localhost:7687",
  user: "neo4j",
  password: "your-password",
});

console.log("✅ Package imported successfully!");

// Test connection
await checkpointer.setup();
console.log("✅ Connected to Neo4j!");

await checkpointer.close();
console.log("✅ All systems ready!");
```

Run it:
```bash
npx tsx test-checkpoint.ts
# or
bun run test-checkpoint.ts
```

## Common Issues

### "Cannot connect to Neo4j"
- Check Neo4j is running: `http://localhost:7474`
- Verify credentials are correct
- Check firewall isn't blocking port 7687

### "Package not found"
- Make sure you installed both packages:
  ```bash
  npm install @langchain/langgraph-checkpoint-neo4j neo4j-driver
  ```

### "TypeScript errors"
- Install type definitions:
  ```bash
  npm install -D @types/node
  ```

## Next Steps

- [Quick Start](Quick-Start) - Your first checkpoint
- [Graph Model](Graph-Model) - Understand the structure
- [Examples](Examples) - See it in action

---

**Need help?** Ask in [Discussions](https://github.com/OthmanAdi/langgraph-checkpoint-neo4j-js/discussions)
