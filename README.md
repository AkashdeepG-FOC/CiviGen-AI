# 🌍 CiviGenesis

> **An Autonomous Multi-Agent AI Simulation in a Post-Apocalyptic World**

CiviGenesis is an AI-powered multi-agent simulation where autonomous survivors attempt to rebuild civilization after a global catastrophe.

Unlike traditional simulation games that rely on scripted NPCs or predefined behavior trees, every survivor in CiviGenesis is an independent AI agent capable of:

- 👀 Perceiving the environment
- 🧠 Remembering past experiences
- 🎯 Planning long-term goals
- 🤝 Communicating with other survivors
- 🛠 Using tools autonomously
- 🏠 Building shelters and settlements
- 🌱 Rebuilding civilization through emergent behavior

The world evolves naturally based on the collective decisions of AI agents rather than hardcoded game logic.

---

# 🚀 Features

- 🤖 Autonomous AI Survivors
- 🧠 LLM-Based Decision Making
- 💾 Persistent Long-Term Memory (RAG)
- 🌎 Dynamic Post-Apocalyptic World
- 🌦 Weather & Environmental Simulation
- ⏰ Day/Night Cycle
- ⚒ Resource Gathering & Crafting
- 🏠 Settlement Building
- 🤝 Communication Between Survivors
- 📦 Tool-Based Action System
- 📈 Real-Time Simulation Dashboard
- 🗺 Interactive World Map

---

## 🏗️ System Architecture

```mermaid
flowchart TD

    UI["Web Dashboard<br/>Map • Logs • Analytics"]

    API["FastAPI API<br/>WebSocket / REST API"]

    SE["Simulation Engine
    <hr/>
    • World Tick Scheduler
    • Day/Night Cycle
    • Weather System
    • Event Manager
    • Resource Regeneration"]

    WS["World State
    <hr/>
    • Map
    • Buildings
    • Resources
    • NPC Locations"]

    ENV["Environment
    <hr/>
    • Radiation
    • Temperature
    • Water
    • Hazards"]

    AM["Agent Manager"]

    A["Survivor A"]
    B["Survivor B"]
    C["Survivor C"]

    AB["Agent Brain
    <hr/>
    • Perception
    • Memory Retrieval
    • Goal Planning
    • LLM Reasoning
    • Tool Selection
    • Action Output"]

    TE["Tool Executor
    <hr/>
    • Move
    • Search
    • Scavenge
    • Craft
    • Build Shelter
    • Hunt
    • Trade
    • Communicate
    • Fight
    • Heal"]

    WU["World Update
    <hr/>
    • Resource Changes
    • Building Changes
    • Health Updates
    • Relationship Updates
    • Event Consequences"]

    MEM["Memory & Knowledge
    <hr/>
    • Episodic Memory
    • Semantic Memory
    • World Knowledge
    • Relationships
    • Learned Skills"]

    UI --> API
    API --> SE

    SE --> WS
    SE --> ENV

    WS --> AM
    ENV --> AM

    AM --> A
    AM --> B
    AM --> C

    A --> AB
    B --> AB
    C --> AB

    AB --> TE
    TE --> WU
    WU --> MEM
```

# 🧠 Agent Cognitive Pipeline

Every survivor follows the same reasoning pipeline.

```
Observe World
      │
      ▼
Perceive Environment
      │
      ▼
Retrieve Memories
      │
      ▼
Prioritize Goals
      │
      ▼
LLM Reasoning
      │
      ▼
Generate Plan
      │
      ▼
Select Tool
      │
      ▼
Execute Action
      │
      ▼
Observe Result
      │
      ▼
Store Memory
```

---

# 🌍 World Simulation

The simulation continuously updates the world through discrete ticks.

```
Simulation Tick

↓

Update Environment

↓

Generate Events

↓

Update Resources

↓

Every Survivor Thinks

↓

Reason with LLM

↓

Execute Tool

↓

Update World

↓

Store Memories

↓

Broadcast Updates

↓

Next Tick
```

---

# 🧩 Core Modules

## Simulation Engine

Responsible for:

- Tick Scheduling
- Time Progression
- Weather
- Day/Night Cycle
- Event Processing
- Resource Management

---

## Agent Manager

Manages all autonomous survivors.

Responsibilities include:

- Scheduling AI agents
- State synchronization
- Tool execution
- Memory updates
- Communication routing

---

## Agent Brain

Each survivor contains:

- Perception
- Memory Retrieval
- Goal Planner
- LLM Reasoning
- Action Planner
- Tool Selection

---

## Memory System

Each survivor maintains persistent memories.

### Episodic Memory

Personal experiences.

Examples:

- Found medicine
- Built shelter
- Lost food

### Semantic Memory

Learned knowledge.

Examples:

- Safe locations
- Crafting recipes
- Water sources

### Relationship Memory

Stores:

- Friends
- Enemies
- Trust
- Trade history

---

# 🛠 Tool System

The LLM never directly modifies the world.

Instead, it selects tools.

Available tools include:

- Move
- Search
- Scavenge
- Gather Water
- Harvest
- Hunt
- Build Shelter
- Repair
- Craft
- Cook
- Trade
- Communicate
- Heal
- Fight
- Explore
- Rest

---

# 🌋 Dynamic World

The environment itself is hostile.

Examples:

- Radiation Zones
- Toxic Areas
- Storms
- Floods
- Wildfires
- Disease Outbreaks
- Resource Scarcity
- Building Collapse

Agents must continuously adapt to survive.

---

# 📦 Resources

Examples include:

- Food
- Water
- Wood
- Stone
- Scrap Metal
- Fuel
- Medicine
- Electronics
- Cloth

Resources are finite and shared across the world.

---

# 🎭 Emergent Gameplay

There are no scripted stories.

Instead, stories emerge naturally through agent interactions.

Example:

```
John becomes hungry.

↓

Searches abandoned supermarket.

↓

Finds medicine.

↓

Trades medicine with Emma.

↓

Emma helps build shelter.

↓

A settlement begins to form.
```

Every simulation produces a unique history.

---

# 🖥 Technology Stack

| Layer | Technology |
|---------|------------|
| Frontend | React + TypeScript |
| 3D Engine | React Three Fiber / Three.js |
| Backend | FastAPI |
| AI Framework | Python |
| LLM | Ollama (Qwen Series) |
| Memory | RAG + Vector Database |
| Database | PostgreSQL |
| Vector Store | pgvector / ChromaDB |
| Real-Time | WebSockets |
| Scheduler | AsyncIO |

---

# 🎯 Vision

Our goal is to create a living AI civilization where survivors are not scripted NPCs but autonomous agents capable of learning, remembering, cooperating, competing, and rebuilding humanity from the ruins of a post-apocalyptic world.

Every simulation should generate a unique civilization driven entirely by AI decisions.

---

# 🚧 Current Status

> 🚀 Active Development

Current focus includes:

- Multi-Agent Framework
- AI Decision Engine
- Persistent Memory
- Tool-Based Actions
- World Simulation
- Dynamic Environment

---

# 📜 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Akash Deep G**

M.Sc. Artificial Intelligence & Machine Learning  
VIT University

---

> *"Civilizations are not scripted—they emerge from countless individual decisions. CiviGenesis brings that idea to life with autonomous AI survivors rebuilding the world from the ashes."*
