# Server Architecture Analysis

**Status**: 🔴 Not Started
**Priority**: 🔥 HIGH - After protocol basics
**Phase**: 2 of 5

## Overview

This directory contains analysis of the Mindustry server's core architecture - the foundation upon which all game systems run. Understanding the architecture is critical before diving into individual systems.

## Goals

Document the server's structural foundation:

- ✅ Server initialization and startup sequence
- ✅ Main game loop and tick processing
- ✅ State management architecture
- ✅ Threading model and concurrency
- ✅ Event system and dispatching
- ✅ Module/subsystem organization
- ✅ Lifecycle management (startup/shutdown)
- ✅ Resource management and cleanup

## Why This Matters

The architecture defines:
- **Execution order**: What happens when, in what sequence
- **State ownership**: Which components own which data
- **Update cadence**: Tick rates, timing, determinism
- **Concurrency model**: Threads, synchronization, race conditions
- **Extension points**: Where systems plug in

Without this foundation, system-specific analysis will lack critical context.

## Analysis Strategy

### Entry Points to Trace

1. **Server Entry Point**:
   - `ServerLauncher.main()` or equivalent
   - Command-line argument parsing
   - Server mode selection

2. **Initialization Sequence**:
   - Framework initialization (Arc)
   - Module loading and registration
   - World creation or loading
   - Network server startup
   - Game state initialization

3. **Main Loop**:
   - Where the game loop lives
   - Tick rate and timing
   - Update phases (input → logic → sync)
   - Frame timing and catchup logic

4. **Shutdown Sequence**:
   - Save operations
   - Network cleanup
   - Resource disposal

### Key Components to Document

**Core Managers**:
- `Logic` - Game logic controller
- `NetServer` - Network server
- `World` - World state container
- `State` - Game state machine
- `Events` - Event dispatcher

**Module System**:
- How modules are loaded
- Initialization order
- Inter-module dependencies

**Timing & Scheduling**:
- Tick rate (ticks per second)
- Fixed vs. variable timestep
- Catchup logic
- Timer systems

## Document Organization

```
architecture/
├── README.md (this file)
├── 01-server-startup.md       # Initialization sequence
├── 02-main-loop.md            # Game loop and tick processing
├── 03-state-management.md     # State machine and managers
├── 04-threading-model.md      # Concurrency and synchronization
├── 05-event-system.md         # Event dispatching
├── 06-module-system.md        # Module loading and lifecycle
├── 07-shutdown.md             # Cleanup and save
└── diagrams/                  # Architecture diagrams
    ├── startup-sequence.md
    ├── component-diagram.md
    └── ...
```

## Key Analysis Questions

### Startup & Initialization
- What is the exact initialization sequence?
- What modules are loaded, in what order?
- How are dependencies resolved?
- How is world state initialized/loaded?
- When does the network server start?
- When is the server considered "ready"?

### Main Loop
- Where is the main loop implemented?
- What is the target tick rate?
- Fixed or variable timestep?
- What happens each tick, in order?
- How are ticks synchronized with wall time?
- What happens if processing takes too long?

### State Management
- What is the game state machine?
- What states exist (menu, playing, paused, etc.)?
- How do state transitions work?
- Where is global state stored?
- Who owns what state?

### Threading Model
- Is the server single-threaded or multi-threaded?
- What operations run on separate threads?
- How is thread synchronization handled?
- Where are potential race conditions?
- Network I/O threading?

### Event System
- How are events dispatched?
- What events exist?
- Synchronous or asynchronous?
- Event ordering guarantees?
- Can events modify state during dispatch?

### Module Architecture
- What modules comprise the server?
- How do modules communicate?
- What's the dependency graph?
- Hot-reloading support?

## Key Source Locations

### Server Entry
```
Mindustry/server/src/mindustry/server/
├── ServerLauncher.java     # Server entry point
└── ...
```

### Core Logic
```
Mindustry/core/src/mindustry/
├── Vars.java               # Global variables and state
├── logic/
│   └── Logic.java          # Main game logic
├── core/
│   ├── GameState.java      # State machine
│   └── ...
├── net/
│   └── Net.java            # Network interface
└── ...
```

### Arc Framework Core
```
Arc/arc-core/src/arc/
├── Core.java               # Framework core
├── ApplicationCore.java    # Application lifecycle
└── ...
```

## Progress Tracking

### Document Status

| Document | Status | Validated |
|----------|--------|-----------|
| Server Startup | 🔴 Not Started | ❌ |
| Main Loop | 🔴 Not Started | ❌ |
| State Management | 🔴 Not Started | ❌ |
| Threading Model | 🔴 Not Started | ❌ |
| Event System | 🔴 Not Started | ❌ |
| Module System | 🔴 Not Started | ❌ |
| Shutdown | 🔴 Not Started | ❌ |

### Milestones

- [ ] Entry point identified and traced
- [ ] Initialization sequence documented
- [ ] Main loop structure documented
- [ ] Tick rate and timing understood
- [ ] State machine documented
- [ ] Threading model analyzed
- [ ] Event system understood
- [ ] Module dependencies mapped
- [ ] Shutdown sequence documented
- [ ] Architecture diagrams created
- [ ] Validation complete

## Analysis Approach

### Step 1: Trace Execution
Start from `main()` and follow execution:
```
main() → initialize() → load_world() → start_network() → run_loop()
```

Document each step with:
- Code references
- What happens
- What state is initialized
- Dependencies created

### Step 2: Identify Components
Create a component diagram showing:
- Major subsystems
- Their relationships
- Data flow
- Control flow

### Step 3: Document Game Loop
Extract the main loop logic:
```
while running:
    process_input()
    update_logic(delta)
    sync_network()
    sleep_until_next_tick()
```

Document timing, order, and responsibilities.

### Step 4: Map State
Document the state machine:
- States and transitions
- What each state means
- Allowed operations per state

### Step 5: Analyze Threading
Identify all threads:
- Main game thread
- Network I/O threads
- Background tasks
- Synchronization points

### Step 6: Validate
Run the server and verify:
- Startup sequence matches documentation
- Tick rate is as documented
- Threading model is correct

## Dependencies

**Depends on**:
- Protocol analysis (partially - need to understand network integration)

**Enables**:
- System-by-system analysis (provides context for how systems fit)
- Game state analysis (provides framework for state management)

## Template Usage

Architecture documents may use the [system analysis template](../templates/system-analysis-template.md) where appropriate, but focus on:
- Sequence diagrams for initialization/shutdown
- Component diagrams for architecture
- State diagrams for state machines
- Timing diagrams for game loop

## Version

- **Mindustry**: v152.2-14-g94fc6482e
- **Arc Framework**: v152.2
- **Analysis Start**: TBD
- **Last Updated**: 2025-10-06

---

**Ready to start?** Begin by locating `ServerLauncher.java` and tracing the startup sequence in `01-server-startup.md`.
