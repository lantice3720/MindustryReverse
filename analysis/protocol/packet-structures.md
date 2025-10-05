# Mindustry Network Protocol - Packet Structures

**Version**: v152.2
**Date**: 2025-10-06
**Status**: Phase 2 - Detailed packet analysis

## Overview

This document provides detailed structural specifications for Mindustry network packets. Each packet is documented with:
- Field-by-field layout
- Data types and serialization methods
- Handler logic and side effects
- Direction (C→S / S→C / Both)
- Reliability (TCP / UDP)

---

## 1. Snapshot Packets (Entity Synchronization)

### 1.1 EntitySnapshotCallPacket (ID 42)

**Direction**: Server → Client
**Reliability**: **Unreliable (UDP)**
**Priority**: Low (0)
**Purpose**: Synchronize entity states (units, bullets, etc.)

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x2A (42)
short   length
byte    compression

[Packet Data]
short   amount              // Number of entities in this snapshot
byte[]  data               // Serialized entity array (via TypeIO.writeBytes)
```

#### Data Array Format

The `data` field contains a serialized array of entities:

```
for each entity (amount times):
    int     entity_id           // Unique entity ID
    byte    entity_type_id      // EntityMapping type (0-255)
    [...]   entity_sync_data    // Via entity.readSync() - varies by type
```

#### Handler Logic (NetClient.entitySnapshot)

```java
for(int j = 0; j < amount; j++){
    int id = input.readInt();
    byte typeID = input.readByte();

    // Find or create entity
    Syncc entity = Groups.sync.getByID(id);
    if(entity == null){
        entity = EntityMapping.map(typeID).get();
        entity.id(id);
        entity.add();  // Add to world
    }

    // Deserialize state
    entity.readSync(reads);

    // Snap position if newly created
    if(created) entity.snapSync();
}
```

**Key Implementation Notes**:
- Errors are logged but **do not disconnect** the client
- Last snapshot timestamp tracked for timeout detection (`lastSnapshotTimestamp`)
- 20-second timeout if no snapshots received (`entitySnapshotTimeout = 1000 * 20`)

---

### 1.2 StateSnapshotCallPacket (ID 111)

**Direction**: Server → Client
**Reliability**: **Unreliable (UDP)**
**Priority**: Low (0)
**Purpose**: Synchronize global game state (wave, time, RNG, team resources)

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x6F (111)
short   length
byte    compression

[Packet Data]
float   waveTime            // Time until next wave (seconds)
int     wave                // Current wave number
int     enemies             // Enemy count
bool    paused              // Game paused flag
bool    gameOver            // Game over flag
int     timeData            // Universe time data
byte    tps                 // Server TPS (ticks per second)
long    rand0               // RNG seed part 1
long    rand1               // RNG seed part 2
byte[]  coreData            // Team core inventories (via TypeIO.writeBytes)
```

#### Core Data Format

```
byte    team_count          // Number of teams with cores
for each team:
    byte    team_id         // Team ID (0-255)
    [ItemModule]            // Serialized item inventory (via ItemModule.read)
```

#### Handler Logic (NetClient.stateSnapshot)

```java
// Update wave state
if(wave > state.wave){
    state.wave = wave;
    Events.fire(new WaveEvent());
}

// Update game state
state.gameOver = gameOver;
state.wavetime = waveTime;
state.wave = wave;
state.enemies = enemies;
state.set(paused ? State.paused : State.playing);
state.serverTps = tps & 0xff;

// Sync RNG (not guaranteed - delta/ping sensitive)
GlobalVars.rand.seed0 = rand0;
GlobalVars.rand.seed1 = rand1;

// Update universe time
universe.updateNetSeconds(timeData);

// Update team core inventories
for each team in coreData:
    Team.all[team_id].data().cores.first().items.read(reads);
```

---

### 1.3 BlockSnapshotCallPacket (ID 11)

**Direction**: Server → Client
**Reliability**: **Unreliable (UDP)**
**Priority**: Low (0)
**Purpose**: Synchronize building states

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x0B (11)
short   length
byte    compression

[Packet Data]
short   amount              // Number of buildings
byte[]  data               // Serialized building array
```

#### Data Array Format

```
for each building (amount times):
    int     tile_position       // Packed tile coordinates
    short   block_id            // Block type ID
    [...]   building_sync_data  // Via building.readSync(reads, version)
```

#### Handler Logic (NetClient.blockSnapshot)

```java
for(int i = 0; i < amount; i++){
    int pos = input.readInt();
    short block = input.readShort();
    Tile tile = world.tile(pos);

    // Validation
    if(tile == null || tile.build == null){
        Log.warn("Missing entity at tile. Skipping.");
        break;
    }
    if(tile.build.block.id != block){
        Log.warn("Block ID mismatch. Skipping.");
        break;
    }

    // Deserialize building state
    tile.build.readSync(reads, tile.build.version());
}
```

**Error Handling**: Mismatches cause early termination (entire snapshot discarded)

---

### 1.4 ClientSnapshotCallPacket (ID 23)

**Direction**: Client → Server
**Reliability**: **Unreliable (UDP)**
**Priority**: **High (2)**
**Purpose**: Client sends its player state to server

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x17 (23)
short   length
byte    compression

[Packet Data]
int     snapshotID          // Incremental snapshot counter
int     unitID              // Controlled unit ID (-1 if dead)
bool    dead                // Player dead flag
float   x                   // Player/unit X position
float   y                   // Player/unit Y position
float   pointerX            // Aim X position
float   pointerY            // Aim Y position
float   rotation            // Unit rotation
float   baseRotation        // Mech base rotation (0 if not mech)
float   xVelocity           // Velocity X
float   yVelocity           // Velocity Y
Tile    mining              // Mining tile (via TypeIO.writeTile)
bool    boosting            // Boosting flag
bool    shooting            // Shooting flag
bool    chatting            // Chat open flag
bool    building            // Building mode flag
Queue<BuildPlan> plans      // Build queue (via TypeIO.writePlansQueueNet)
float   viewX               // Camera X
float   viewY               // Camera Y
float   viewWidth           // Camera width
float   viewHeight          // Camera height
```

#### Server Handler (NetServer.clientSnapshot)

- Validates player connection (`con.player != null && !con.kicked`)
- Updates server-side player state
- Used for input validation and anti-cheat
- Sent every `playerSyncTime` ticks (default: 4 ticks = 15 syncs/sec)

---

## 2. Player Input Packets

### 2.1 UnitControlCallPacket (ID 128)

**Direction**: Client → Server (forwarded S→C)
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Player takes control of a unit

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x80 (128)
short   length
byte    compression

[Packet Data - Client to Server]
Unit    unit                // Target unit (via TypeIO.writeUnit)

[Packet Data - Server to Client]
Player  player              // Controlling player (via TypeIO.writeEntity)
Unit    unit                // Controlled unit
```

#### Handler Logic

**Server Side**:
```java
InputHandler.unitControl(player, unit);
Call.unitControl__forward(con, player, unit);  // Broadcast to other clients
```

**Client Side**:
```java
InputHandler.unitControl(player, unit);  // Update UI
```

---

### 2.2 TileConfigCallPacket (ID 117)

**Direction**: Client → Server (forwarded S→C)
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Configure building settings

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x75 (117)
short   length
byte    compression

[Packet Data - Client to Server]
Building build              // Target building (via TypeIO.writeBuilding)
Object   value              // Config value (via TypeIO.writeObject)

[Packet Data - Server to Client]
Player   player             // Configuring player
Building build              // Target building
Object   value              // Config value
```

#### Handler Logic

**Server Side**:
```java
InputHandler.tileConfig(player, build, value);
Call.tileConfig__forward(con, player, build, value);
```

**Config Value Types**:
- Integer: Item/liquid selection
- IntSeq: Logic processor connections
- Point2: Position/coordinate configs
- Content: Block/unit type selection
- Custom types via TypeIO polymorphic serialization

---

### 2.3 BeginBreakCallPacket (ID 9)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Start breaking a block

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x09 (9)
short   length
byte    compression

[Packet Data]
Unit    unit                // Breaking unit (via TypeIO.writeUnit)
Team    team                // Unit's team (via TypeIO.writeTeam)
int     x                   // Tile X coordinate
int     y                   // Tile Y coordinate
```

#### Handler Logic (Build.beginBreak)

```java
Tile tile = world.tile(x, y);
// Play break animation
// Start break progress indicator
```

---

### 2.4 BeginPlaceCallPacket (ID 10)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Start placing a block

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x0A (10)
short   length
byte    compression

[Packet Data]
Unit    unit                // Placing unit (via TypeIO.writeUnit)
Block   result              // Block to place (via TypeIO.writeBlock)
Team    team                // Team (via TypeIO.writeTeam)
int     x                   // Tile X
int     y                   // Tile Y
int     rotation            // Block rotation (0-3)
Object  placeConfig         // Initial config (via TypeIO.writeObject)
```

#### Handler Logic (Build.beginPlace)

```java
// Validate placement
// Show placement preview
// Deduct resources (if applicable)
```

---

## 3. World State Packets

### 3.1 SetTileCallPacket (ID 102)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Set tile block and team

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x66 (102)
short   length
byte    compression

[Packet Data]
Tile    tile                // Target tile (via TypeIO.writeTile)
Block   block               // Block to set (via TypeIO.writeBlock)
Team    team                // Owning team (via TypeIO.writeTeam)
int     rotation            // Block rotation
```

#### Handler Logic (Tile.setTile)

```java
tile.setBlock(block, team, rotation);
// Updates world state
// Triggers construction events
```

---

### 3.2 BuildDestroyedCallPacket (ID 12)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Notify that a building was destroyed

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x0C (12)
short   length
byte    compression

[Packet Data]
Building build              // Destroyed building (via TypeIO.writeBuilding)
```

#### Handler Logic (Tile.buildDestroyed)

```java
// Play destruction effects
// Remove building from world
// Drop items (if configured)
// Update team statistics
```

---

### 3.3 TransferItemToCallPacket (ID 122)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Transfer item from unit to building

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x7A (122)
short   length
byte    compression

[Packet Data]
Unit     unit               // Source unit (via TypeIO.writeUnit)
Item     item               // Item type (via TypeIO.writeItem)
int      amount             // Item count
float    x                  // Transfer position X
float    y                  // Transfer position Y
Building build              // Target building (via TypeIO.writeBuilding)
```

#### Handler Logic (InputHandler.transferItemTo)

```java
// Validate unit has items
// Transfer items to building
// Play transfer effect at (x, y)
// Update inventories
```

---

## 4. Disconnect & Session Management

### 4.1 KickCallPacket (ID 52)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: **High (2)**
**Purpose**: Server kicks client with reason

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x34 (52)
short   length
byte    compression

[Packet Data]
String  reason              // Kick reason (via TypeIO.writeString)
```

#### Handler Logic (NetClient.kick)

```java
// Disconnect client
// Show kick dialog with reason
// Return to main menu
```

**Common Kick Reasons**:
- `clientOutdated` - Version mismatch (client too old)
- `serverOutdated` - Version mismatch (server too old)
- `banned` - Player is banned
- `kick` - Admin kicked player
- `recentKick` - Kick cooldown active
- `playerLimit` - Server full
- `nameInUse` - Name already taken
- `invalidName` - Invalid player name
- `modMismatch` - Mod compatibility issue

---

### 4.2 PlayerDisconnectCallPacket (ID 66)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Notify clients that a player disconnected

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x42 (66)
short   length
byte    compression

[Packet Data]
int     playerid            // Disconnected player entity ID
```

#### Handler Logic (NetClient.playerDisconnect)

```java
// Mark entity as removed
netClient.addRemovedEntity(playerid);

// Remove player from groups
Groups.player.removeByID(playerid);

// Show disconnect message (if configured)
```

---

## 5. Chat & UI Packets

### 5.1 SendChatMessageCallPacket (ID 80)

**Direction**: Client → Server
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Send chat message

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x50 (80)
short   length
byte    compression

[Packet Data]
String  message             // Chat message (via TypeIO.writeString)
```

#### Server Handler (NetClient.sendChatMessage)

```java
// Validate message (length, spam filter, etc.)
// Format message with player name
// Broadcast to all clients
// Log to server console
```

**Validation**:
- Max length: typically 150 characters
- Spam filter: rate limiting per player
- Command prefix: `/` triggers admin commands (if player is admin)

---

### 5.2 InfoMessageCallPacket (ID 48)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Display info message to client

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x30 (48)
short   length
byte    compression

[Packet Data]
String  message             // Message text (via TypeIO.writeString)
```

#### Handler Logic (Menus.infoMessage)

```java
// Show info dialog with message
// Center dialog on screen
// OK button to dismiss
```

**Use Cases**:
- Server announcements
- Game event notifications
- Admin messages
- Error notifications

---

### 5.3 WorldDataBeginCallPacket (ID 141)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Signal start of world data transmission

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x8D (141)
short   length = 0
byte    compression = 0

[No packet data - just a signal]
```

#### Handler Logic (NetClient.worldDataBegin)

```java
// Reset world state
// Prepare for StreamBegin/StreamChunk packets
// Show loading screen
```

**Flow**:
1. `WorldDataBeginCallPacket` (signal)
2. `StreamBegin` (ID 0) - announce stream size
3. Multiple `StreamChunk` (ID 1) - transfer data
4. Client loads world
5. `ConnectConfirm` (ID 28) - client ready

---

## 6. Player Action Packets

### 6.1 DropItemCallPacket (ID 38)

**Direction**: Client → Server
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Player drops item from inventory

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x26 (38)
short   length
byte    compression

[Packet Data]
float   angle               // Drop direction angle (radians)
```

#### Server Handler (InputHandler.dropItem)

```java
// Validate player has items to drop
// Calculate drop position from angle
// Spawn item entity in world
// Remove from player inventory
```

**Use Cases**:
- Manual inventory management
- Transferring items to other players
- Clearing inventory space

---

### 6.2 RequestItemCallPacket (ID 76)

**Direction**: Client → Server (forwarded S→C)
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Request items from a building

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x4C (76)
short   length
byte    compression

[Packet Data - Client to Server]
Building build              // Target building (via TypeIO.writeBuilding)
Item     item               // Item type (via TypeIO.writeItem)
int      amount             // Requested amount

[Packet Data - Server to Client]
Player   player             // Requesting player
Building build              // Target building
Item     item               // Item type
int      amount             // Requested amount
```

#### Handler Logic

**Server Side**:
```java
InputHandler.requestItem(player, build, item, amount);
Call.requestItem__forward(con, player, build, item, amount);
```

**Client Side**:
```java
InputHandler.requestItem(player, build, item, amount);
// Show item request visual feedback
```

**Validation**:
- Building must have requested items
- Player unit must be within range
- Amount clamped to available inventory

---

## 7. Entity Lifecycle Packets

### 7.1 UnitSpawnCallPacket (ID 136)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Low (0)
**Purpose**: Spawn a new unit entity

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x88 (136)
short   length
byte    compression

[Packet Data]
UnitSyncContainer container  // via TypeIO.writeUnitContainer
```

#### UnitSyncContainer Format

```
int      unit_id            // Entity ID
byte     unit_type_id       // UnitType ID
Team     team               // Unit's team
float    x                  // Spawn X position
float    y                  // Spawn Y position
float    rotation           // Initial rotation
[...]    additional_sync    // Type-specific data
```

#### Handler Logic (Units.unitSpawn)

```java
// Create unit of specified type
// Set position and rotation
// Add to entity group
// Play spawn effect
```

---

### 7.2 UnitDeathCallPacket (ID 129)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Notify that a unit died

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x81 (129)
short   length
byte    compression

[Packet Data]
int     uid                 // Dead unit's entity ID
```

#### Handler Logic (Units.unitDeath)

```java
Unit unit = Groups.unit.getByID(uid);
if(unit != null){
    // Play death effect
    // Drop items if applicable
    // Remove from entity groups
    // Trigger death events
}
```

**Important**: Unit must exist on client before this packet

---

### 7.3 PlayerSpawnCallPacket (ID 67)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Spawn player at a core tile

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x43 (67)
short   length
byte    compression

[Packet Data]
Tile    tile                // Spawn tile (via TypeIO.writeTile)
Player  player              // Player entity (via TypeIO.writeEntity)
```

#### Handler Logic (CoreBlock.playerSpawn)

```java
// Validate tile is a core
// Spawn player unit at core
// Reset player state (health, items, etc.)
// Play spawn effect
// Focus camera on player
```

**Trigger Conditions**:
- First spawn after connection
- Respawn after death
- Wave start (if configured)

---

## 8. Effect & Visual Packets

### 8.1 EffectCallPacket (ID 39)

**Direction**: Server → Client
**Reliability**: **Unreliable (UDP)**
**Priority**: Normal (0)
**Purpose**: Play visual effect at position

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x27 (39)
short   length
byte    compression

[Packet Data]
Effect  effect              // Effect type (via TypeIO.writeEffect)
float   x                   // Effect X position
float   y                   // Effect Y position
float   rotation            // Effect rotation
Color   color               // Effect color (via TypeIO.writeColor)
```

#### Handler Logic (NetClient.effect)

```java
// Play particle effect at position
// Apply rotation and color
// Effect lifetime managed by client
```

**Use Cases**:
- Explosions
- Bullet impacts
- Building construction/destruction
- Status effect indicators

**Unreliable**: Can be dropped without gameplay impact (visual only)

---

### 8.2 SpawnEffectCallPacket (ID 110)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Play unit spawn effect

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x6E (110)
short   length
byte    compression

[Packet Data]
float     x                 // Spawn X position
float     y                 // Spawn Y position
float     rotation          // Unit rotation
UnitType  u                 // Unit type (via TypeIO.writeUnitType)
```

#### Handler Logic (WaveSpawner.spawnEffect)

```java
// Play type-specific spawn effect
// Includes warp-in animation, particles, sound
// Effect duration based on unit type
```

**Difference from EffectCallPacket**: Type-specific complex animation vs. generic particle effect

---

### 8.3 SoundAtCallPacket (ID 109)

**Direction**: Server → Client
**Reliability**: **Unreliable (UDP)**
**Priority**: Normal (0)
**Purpose**: Play positional sound effect

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x6D (109)
short   length
byte    compression

[Packet Data]
Sound   sound               // Sound asset (via TypeIO.writeSound)
float   x                   // Sound X position
float   y                   // Sound Y position
float   volume              // Volume multiplier (0.0-1.0+)
float   pitch               // Pitch multiplier (0.5-2.0 typical)
```

#### Handler Logic (NetClient.soundAt)

```java
// Play sound at world position
// Apply 3D audio (distance attenuation, panning)
// Adjust volume and pitch
```

**Audio System**:
- Distance-based volume falloff
- Stereo panning based on listener position
- Multiple sounds can overlap

**Unreliable**: Audio glitches acceptable vs. bandwidth cost

---

## 9. Resource & State Management

### 9.1 SetItemCallPacket (ID 92)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Set building's item inventory amount

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x5C (92)
short   length
byte    compression

[Packet Data]
Building build              // Target building (via TypeIO.writeBuilding)
Item     item               // Item type (via TypeIO.writeItem)
int      amount             // Item count
```

#### Handler Logic (InputHandler.setItem)

```java
// Validate building exists and has inventory
// Set item count directly (overwrite, not add)
// Update UI displays
```

**Use Cases**:
- Admin commands (`/fill`, `/clear`)
- Sandbox mode item manipulation
- Synchronizing building state after load

**Security**: Server-only, never sent by client

---

### 9.2 SetRulesCallPacket (ID 99)

**Direction**: Server → Client
**Reliability**: TCP
**Priority**: Normal (0)
**Purpose**: Update game rules

#### Wire Format

```
[Packet Envelope]
byte    packet_id = 0x63 (99)
short   length
byte    compression

[Packet Data]
Rules   rules               // Complete rules object (via TypeIO.writeRules)
```

#### Rules Structure

The `Rules` object contains ~100+ game configuration fields:

```
// Core settings
bool    pvp                 // PvP mode enabled
bool    infiniteResources   // Infinite resources
bool    fire                // Fire damage enabled
float   buildSpeedMultiplier
float   unitDamageMultiplier

// Wave settings
int     waveSpacing         // Ticks between waves
float   waveSpacingMultiplier

// Team rules (per-team)
TeamRule[] teams            // 256 teams max

// Advanced
ObjectMap<String, String> tags
String  modeName
... (many more fields)
```

#### Handler Logic (NetClient.setRules)

```java
// Replace current game rules
// Trigger rules changed event
// UI updates (HUD, indicators)
// Recalculate derived values
```

**Sent When**:
- Server startup / map load
- Admin changes rules via command
- Mode switches (PvP <-> Co-op)

**Serialization**: ~500-2000 bytes depending on customization

---

## 10. TypeIO Serialization Reference

All packets use `TypeIO` for polymorphic object serialization. Key methods:

### Entities & Objects

```java
// Entities (units, players, buildings)
TypeIO.writeEntity(Writes w, Entityc entity)  // Writes entity ID (int) or -1 if null
TypeIO.readEntity(Reads r) -> Entityc         // Reads entity by ID from Groups

// Units
TypeIO.writeUnit(Writes w, Unit unit)         // Same as writeEntity
TypeIO.readUnit(Reads r) -> Unit

// Buildings
TypeIO.writeBuilding(Writes w, Building b)    // Same as writeEntity
TypeIO.readBuilding(Reads r) -> Building

// Generic objects (24 type tags)
TypeIO.writeObject(Writes w, Object obj)      // Polymorphic with type tag
TypeIO.readObject(Reads r) -> Object
```

### Content & Game Data

```java
// Blocks, items, units, etc.
TypeIO.writeBlock(Writes w, Block block)      // Writes block ID (short)
TypeIO.readBlock(Reads r) -> Block

TypeIO.writeItem(Writes w, Item item)         // Writes item ID (short)
TypeIO.readItem(Reads r) -> Item

TypeIO.writeTeam(Writes w, Team team)         // Writes team ID (byte)
TypeIO.readTeam(Reads r) -> Team

// Tiles
TypeIO.writeTile(Writes w, Tile tile)         // Writes packed position (int)
TypeIO.readTile(Reads r) -> Tile
```

### Collections

```java
// Byte arrays
TypeIO.writeBytes(Writes w, byte[] bytes)     // Writes length (int) + data
TypeIO.readBytes(Reads r) -> byte[]

// Build plans queue
TypeIO.writePlansQueueNet(Writes w, Queue<BuildPlan> plans)
TypeIO.readPlansQueue(Reads r) -> Queue<BuildPlan>
```

---

## 7. Implementation Checklist for Rust

### Snapshot System ✅ Ready

- [x] EntitySnapshotCallPacket structure
- [x] StateSnapshotCallPacket structure
- [x] BlockSnapshotCallPacket structure
- [x] ClientSnapshotCallPacket structure
- [x] Entity ID mapping (EntityMapping)
- [x] Sync protocol (readSync/writeSync per entity type)
- [ ] Entity type registry (need to document all entity types)
- [ ] Building versioning (version() field)

### Player Input ✅ Ready

- [x] UnitControlCallPacket structure
- [x] TileConfigCallPacket structure
- [x] BeginBreakCallPacket structure
- [x] BeginPlaceCallPacket structure
- [ ] InputHandler validation logic
- [ ] Permission checks (can player perform action?)
- [ ] Resource deduction logic

### World State ✅ Ready

- [x] SetTileCallPacket structure
- [x] BuildDestroyedCallPacket structure
- [x] TransferItemToCallPacket structure
- [ ] World modification validation
- [ ] Event triggering (construction, destruction)
- [ ] Effect synchronization

### Session Management ✅ Ready

- [x] KickCallPacket structure
- [x] PlayerDisconnectCallPacket structure
- [x] All kick reasons documented
- [ ] Kick reason localization (optional)
- [ ] Ban list integration

### Chat & UI ✅ Ready

- [x] SendChatMessageCallPacket structure
- [x] InfoMessageCallPacket structure
- [x] WorldDataBeginCallPacket structure
- [ ] Chat validation (spam, length, profanity)
- [ ] Admin command parsing
- [ ] Message formatting

---

## 8. Next Analysis Priorities

### High Priority (Critical for MVP)

1. **Entity Type Registry** - Document all entity types and their IDs
2. **Sync Data Formats** - Per-entity-type sync format (unit types, bullet types)
3. **Content Loading** - How blocks/units/items are registered and referenced
4. **Validation Logic** - InputHandler permission checks and anti-cheat

### Medium Priority (Full Feature Parity)

5. **Effect Packets** - Visual/audio effects (IDs 39, 40, 41, 108, 109)
6. **Menu System** - UI menus (IDs 58, 59, 43, 46)
7. **Objective System** - Mission objectives (IDs 16, 26, 94)
8. **Advanced Building** - Payload, logic, unit assembly

### Low Priority (Polish)

9. **Trace System** - Player traces (ID 119)
10. **Camera Control** - Spectator mode (ID 87)
11. **Weather System** - Weather effects (ID 32)

---

## Validation Notes

**Validated**:
- ✅ Packet structures match generated code exactly
- ✅ TypeIO serialization methods confirmed
- ✅ Handler method signatures verified

**Needs Validation**:
- ⏳ Entity sync data formats (per entity type)
- ⏳ Building versioning behavior
- ⏳ Config value type mappings
- ⏳ Actual kick reason strings

**Next Steps**:
1. Capture entity snapshot packets to decode sync formats
2. Document all entity types and their sync data
3. Trace InputHandler validation logic
4. Build content type registry (blocks, items, units)

---

**Document Status**: 📊 **25+ packets fully documented** (18% of 142 total)