# Mindustry Reverse Engineering Analysis

This directory contains the complete reverse engineering analysis of Mindustry, organized to support the Rust server reimplementation project.

## Mission

Create comprehensive documentation that enables the implementation team to build a Rust server **without needing to read the original Java source code**. Each document should be detailed enough to implement the feature from specification alone.

## Analysis Organization

### 📡 [Protocol](./protocol/)
Network protocol specifications - the communication contract between client and server.

**Status**: Not started
**Priority**: HIGHEST - Start here

### 🏗️ [Architecture](./architecture/)
Core server architecture - initialization, main loop, state management, threading.

**Status**: Not started
**Priority**: HIGH

### 🎮 [Systems](./systems/)
Individual game systems - blocks, units, items, power, combat, etc.

**Status**: Not started
**Priority**: MEDIUM (after protocol and architecture)

### 📦 [Content](./content/)
Content system - how game content (blocks, units, items) is defined and loaded.

**Status**: Not started
**Priority**: MEDIUM

### 📝 [Templates](./templates/)
Documentation templates for consistent analysis output.

**Contents**:
- [Protocol Spec Template](./templates/protocol-spec-template.md)
- [System Analysis Template](./templates/system-analysis-template.md)

## Analysis Workflow

### Phase 1: Protocol Layer (CURRENT)
1. Document network packet structures
2. Map packet handlers and their effects
3. Understand connection lifecycle
4. Document serialization mechanisms

### Phase 2: Core Architecture
1. Trace server startup sequence
2. Document game loop and tick processing
3. Map state managers
4. Understand threading model

### Phase 3: Game State & World Model
1. Document world and tile structures
2. Analyze save/load mechanisms
3. Map entity system
4. Distinguish authoritative vs. derived state

### Phase 4: System-by-System Analysis
Priority order:
1. Block/Building System
2. Unit System
3. Item/Liquid Transport
4. Power System
5. Combat System
6. Team/Player Management
7. Wave/Enemy Spawning

### Phase 5: Content System
1. Content loading and registration
2. Type hierarchies
3. Stats and properties

## Success Criteria

Each analysis document should meet these criteria:
- ✅ Implementation possible without reading Java source
- ✅ All data structures specified with types
- ✅ Algorithms in pseudocode/formulas
- ✅ Edge cases documented
- ✅ Integration points defined
- ✅ Constants extracted
- ✅ Validated against packet captures/tests

## Analysis Approach

**Bottom-up (AI Agent)**: Code-level analysis using Serena MCP (symbolic navigation) and claude-context MCP (semantic search)

**Top-down (Human)**: Packet captures, behavioral observation, validation

**Collaboration**: Iterative refinement through feedback

## Quick Start

1. **Start with Protocol**: Begin analysis in [protocol/](./protocol/)
2. **Use Templates**: Copy from [templates/](./templates/) for consistency
3. **Reference Code**: Use format `file_path:line_number` for all code references
4. **Validate**: Cross-reference with packet captures and behavioral tests

## Version

- **Mindustry**: v152.2-14-g94fc6482e
- **Arc Framework**: v152.2
- **Analysis Date**: 2025-10-06

---

*For AI agents: See [../CLAUDE.md](../CLAUDE.md) for detailed workflow and tool usage guidelines.*
