# 🤖 DIU MCP Servers

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-Compatible-blue)](https://modelcontextprotocol.io)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Discord](https://img.shields.io/discord/YOUR_DISCORD_ID?color=7289da&label=Discord)](https://discord.gg/rXQDgpgaW8)

> Model Context Protocol servers for the DIU OS platform — connect any LLM to quantum physics simulations, knowledge bases, and learning progress tracking.

## 🌟 What is MCP?

[Model Context Protocol (MCP)](https://modelcontextprotocol.io) is an open standard by Anthropic that enables AI models to interact with external tools and data sources. Think of it as "USB-C for AI" — one protocol to connect any LLM to any tool.

**DIU MCP Servers** provide three specialized servers for scientific education:

| Server | Purpose | Key Tools |
|--------|---------|-----------|
| 🔬 **Physics** | Control quantum simulations | `run_simulation`, `set_parameters` |
| 📚 **Knowledge** | Query scientific concepts | `search`, `explain`, `get_formula` |
| 📊 **Progress** | Track learning achievements | `get_stats`, `update_progress` |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        DIU Platform                             │
│  ┌────────────────┐                                             │
│  │   Frontend     │◄──────────────────────────────────────┐     │
│  │   (React)      │                                       │     │
│  └───────┬────────┘                                       │     │
│          │                                                │     │
│          ▼                                                │     │
│  ┌────────────────┐      ┌────────────────────────────┐   │     │
│  │  DIU Backend   │◄────►│      MCP Client            │   │     │
│  │   (Rust)       │      │  (AI Assistant Host)       │─-─┘     │
│  └───────┬────────┘      └───────────┬────────────────┘         │
└──────────│───────────────────────────│──────────────────────────┘
           │                           │
           │              ┌────────────┴────────────┐
           │              │      MCP Protocol       │
           │              │    (JSON-RPC 2.0)       │
           │              └────────────┬────────────┘
           │                           │
           │         ┌─────────────────┼─────────────────┐
           │         │                 │                 │
           │         ▼                 ▼                 ▼
           │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
           │  │   Physics   │  │  Knowledge  │  │  Progress   │
           │  │   Server    │  │   Server    │  │   Server    │
           │  │             │  │             │  │             │
           │  │ • Simulate  │  │ • RAG       │  │ • XP/Level  │
           │  │ • Calculate │  │ • Search    │  │ • Streaks   │
           │  │ • Params    │  │ • Glossary  │  │ • Achieve.  │
           │  └─────────────┘  └─────────────┘  └─────────────┘
```

---

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/diu-os/mcp-servers.git
cd mcp-servers

# Install dependencies
npm install

# Build all servers
npm run build
```

### Connect to Claude Desktop

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
  "mcpServers": {
    "diu-physics": {
      "command": "node",
      "args": ["/path/to/mcp-servers/dist/physics/index.js"]
    },
    "diu-knowledge": {
      "command": "node",
      "args": ["/path/to/mcp-servers/dist/knowledge/index.js"]
    },
    "diu-progress": {
      "command": "node",
      "args": ["/path/to/mcp-servers/dist/progress/index.js"]
    }
  }
}
```

Restart Claude Desktop to activate the servers.

### Verify Installation

In Claude Desktop, try:

> "What quantum physics experiments can you simulate?"

Claude should list available experiments from the Physics server.

---

## 🔬 Physics Server

Control quantum physics simulations programmatically.

### Tools

#### `get_experiments`

List all available physics experiments.

```typescript
// Returns
{
  experiments: [
    {
      id: "double_slit",
      name: "Double-Slit Experiment", 
      description: "Wave-particle duality demonstration",
      parameters: ["wavelength", "slitDistance", "slitWidth", "observerEnabled"]
    },
    {
      id: "quantum_tunneling",
      name: "Quantum Tunneling",
      description: "Particle passing through potential barrier"
    },
    // ...
  ]
}
```

#### `run_simulation`

Execute a physics simulation with given parameters.

```typescript
// Input
{
  experiment: "double_slit",
  parameters: {
    wavelength: 500,        // nm (400-700)
    slitDistance: 0.5,      // mm
    slitWidth: 0.1,         // mm
    observerEnabled: false
  }
}

// Returns
{
  success: true,
  result: {
    interferencePattern: [...],
    peakPositions: [...],
    fraunhoferDiffraction: true
  }
}
```

#### `get_parameters`

Get current simulation state.

```typescript
// Returns
{
  experiment: "double_slit",
  wavelength: 500,
  slitDistance: 0.5,
  slitWidth: 0.1,
  observerEnabled: false,
  timestamp: "2025-01-08T10:30:00Z"
}
```

#### `set_parameter`

Modify a single simulation parameter.

```typescript
// Input
{
  parameter: "wavelength",
  value: 632.8  // He-Ne laser wavelength
}

// Returns
{
  success: true,
  previousValue: 500,
  newValue: 632.8
}
```

### Example Conversation

> **User**: "Set up the double-slit experiment with a He-Ne laser (632.8nm) and narrow slits"
>
> **Claude**: *[calls set_parameter for wavelength=632.8, slitWidth=0.05]*
> 
> I've configured the double-slit experiment with:
> - Wavelength: 632.8nm (He-Ne laser, red light)
> - Slit width: 0.05mm (narrow slits for clearer interference)
>
> Would you like me to run the simulation?

---

## 📚 Knowledge Server

Query the DIU OS knowledge base for scientific concepts and explanations.

### Tools

#### `search_concepts`

Semantic search across physics concepts.

```typescript
// Input
{
  query: "wave-particle duality",
  limit: 5
}

// Returns
{
  results: [
    {
      id: "wave_particle_duality",
      title: "Wave-Particle Duality",
      summary: "Fundamental concept in quantum mechanics...",
      relevanceScore: 0.95
    },
    // ...
  ]
}
```

#### `get_explanation`

Get a detailed explanation of a concept at specified difficulty level.

```typescript
// Input
{
  conceptId: "wave_particle_duality",
  level: "beginner"  // beginner | intermediate | advanced
}

// Returns
{
  concept: "Wave-Particle Duality",
  level: "beginner",
  explanation: "Imagine light as something that can act like...",
  analogies: ["Think of water waves vs. water droplets"],
  relatedConcepts: ["photon", "de_broglie_wavelength"]
}
```

#### `get_formula`

Retrieve mathematical formulas with explanations.

```typescript
// Input
{
  formulaId: "de_broglie_wavelength"
}

// Returns
{
  name: "de Broglie Wavelength",
  latex: "\\lambda = \\frac{h}{p} = \\frac{h}{mv}",
  variables: {
    "λ": "wavelength (m)",
    "h": "Planck constant (6.626×10⁻³⁴ J·s)",
    "p": "momentum (kg·m/s)",
    "m": "mass (kg)",
    "v": "velocity (m/s)"
  },
  example: "For an electron at 1% speed of light..."
}
```

#### `get_glossary_term`

Quick definition lookup.

```typescript
// Input
{
  term: "superposition"
}

// Returns
{
  term: "Superposition",
  definition: "A quantum state where a particle exists in multiple states simultaneously until measured.",
  category: "Quantum Mechanics",
  seeAlso: ["measurement_problem", "wave_function_collapse"]
}
```

---

## 📊 Progress Server

Track student learning progress and achievements.

### Tools

#### `get_user_stats`

Get current user's learning statistics.

```typescript
// Returns
{
  userId: "user_123",
  level: 5,
  xp: 2450,
  xpToNextLevel: 550,
  streak: 7,
  completedExperiments: 12,
  totalTimeMinutes: 340,
  badges: ["first_experiment", "week_streak", "quantum_explorer"]
}
```

#### `record_experiment`

Log a completed experiment for progress tracking.

```typescript
// Input
{
  experimentId: "double_slit",
  duration: 15,  // minutes
  parameters: {
    wavelength: 500,
    slitDistance: 0.5
  },
  notes: "Observed clear interference pattern"
}

// Returns
{
  success: true,
  xpEarned: 50,
  newAchievements: [],
  streakUpdated: true
}
```

#### `get_achievements`

List all available and earned achievements.

```typescript
// Returns
{
  earned: [
    {
      id: "first_experiment",
      name: "First Steps",
      description: "Complete your first experiment",
      earnedAt: "2025-01-01T10:00:00Z"
    }
  ],
  available: [
    {
      id: "quantum_master",
      name: "Quantum Master",
      description: "Complete all quantum experiments",
      progress: "8/15"
    }
  ]
}
```

#### `get_recommendations`

AI-powered learning recommendations.

```typescript
// Returns
{
  nextExperiment: {
    id: "quantum_tunneling",
    reason: "Builds on your understanding of wave functions"
  },
  conceptsToReview: ["probability_amplitude", "barrier_potential"],
  estimatedTime: "20 minutes"
}
```

---

## 📁 Project Structure

```
mcp-servers/
├── src/
│   ├── physics/              # Physics Simulation Server
│   │   ├── index.ts          # Server entry point
│   │   ├── tools/            # Tool implementations
│   │   │   ├── experiments.ts
│   │   │   ├── simulation.ts
│   │   │   └── parameters.ts
│   │   └── types.ts          # TypeScript types
│   │
│   ├── knowledge/            # Knowledge Base Server
│   │   ├── index.ts
│   │   ├── tools/
│   │   │   ├── search.ts
│   │   │   ├── explain.ts
│   │   │   └── formulas.ts
│   │   └── data/             # Static knowledge base
│   │       ├── concepts.json
│   │       └── formulas.json
│   │
│   ├── progress/             # Progress Tracking Server
│   │   ├── index.ts
│   │   ├── tools/
│   │   │   ├── stats.ts
│   │   │   ├── achievements.ts
│   │   │   └── recommendations.ts
│   │   └── storage.ts        # Persistence layer
│   │
│   └── shared/               # Shared utilities
│       ├── types.ts
│       ├── validation.ts
│       └── errors.ts
│
├── tests/                    # Test suites
├── docs/                     # Additional documentation
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🛠️ Development

### Prerequisites

- Node.js 18+
- npm or yarn
- TypeScript 5.0+

### Setup

```bash
# Install dependencies
npm install

# Development mode (watch)
npm run dev

# Run tests
npm test

# Build for production
npm run build

# Lint code
npm run lint
```

### Testing with MCP Inspector

```bash
# Install MCP Inspector
npm install -g @modelcontextprotocol/inspector

# Run inspector with physics server
mcp-inspector node dist/physics/index.js
```

### Creating a New Tool

```typescript
// src/physics/tools/my-new-tool.ts
import { Tool, ToolResult } from '../../shared/types';

export const myNewTool: Tool = {
  name: 'my_new_tool',
  description: 'Description of what this tool does',
  inputSchema: {
    type: 'object',
    properties: {
      param1: { type: 'string', description: 'First parameter' },
      param2: { type: 'number', description: 'Second parameter' }
    },
    required: ['param1']
  },
  
  async execute(args: { param1: string; param2?: number }): Promise<ToolResult> {
    // Implementation
    return {
      content: [{
        type: 'text',
        text: JSON.stringify({ success: true, result: '...' })
      }]
    };
  }
};
```

---

## 🔒 Security Considerations

### Data Privacy

- No user data is sent to external services
- Progress data stored locally by default
- Optional cloud sync with encryption

### Input Validation

All tool inputs are validated against JSON schemas before execution.

### Rate Limiting

Default limits (configurable):
- 100 requests/minute per tool
- 1000 requests/hour per server

---

## 🗺️ Roadmap

### v0.1.0 (Current)
- [x] Physics Server (basic experiments)
- [x] Knowledge Server (static content)
- [x] Progress Server (in-memory)

### v0.2.0 (Q1 2025)
- [ ] Vector search with Qdrant
- [ ] PostgreSQL persistence
- [ ] More physics experiments

### v0.3.0 (Q2 2025)
- [ ] External MCP connectors (ArXiv, Wolfram Alpha)
- [ ] Real-time CDC integration
- [ ] Multi-language support

### v1.0.0 (Q3 2025)
- [ ] Production-ready stability
- [ ] Full test coverage
- [ ] Performance optimization

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Quick Contribution Guide

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'feat(physics): add new experiment'`
4. Push: `git push origin feature/amazing-feature`
5. Open Pull Request

### Areas We Need Help

- [ ] New physics experiments
- [ ] Knowledge base content
- [ ] Documentation improvements
- [ ] Bug fixes and tests

---

## 📚 Resources

- [MCP Documentation](https://modelcontextprotocol.io/docs)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [DIU OS Documentation](https://github.com/diu-os/diu-docs)
- [DIU OS Physics Tutorial](https://github.com/diu-os/physics-tutorial)

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built for DIU OS — the Scientific Operating System**

[Website](https://diu-os.org) · [Developer Portal](https://dev.diu-os.org) · [Discord](https://discord.gg/rXQDgpgaW8)

</div>
