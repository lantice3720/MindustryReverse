# Mindustry Network Protocol - Packet Catalog

**Version**: v152.2
**Generated**: 2025-10-06

## Packet ID Assignment

Packets are registered sequentially during static initialization in `Net.java`:
1. Built-in packets (IDs 0-3) - defined in `Packets.java`
2. Generated call packets (IDs 4-141) - generated via `@Remote` annotation

**Packet ID Formula**: `ID = registration order index` (0-based)

## Built-in Packets (IDs 0-3)

| ID | Packet Class | Direction | Purpose | Priority | Reliable |
|----|-------------|-----------|---------|----------|----------|
| 0  | StreamBegin | Both | Initiates a streamed transfer | Normal | Yes |
| 1  | StreamChunk | Both | Chunk of streamed data | Normal | Yes |
| 2  | WorldStream | Both | World state streaming | Normal | Yes |
| 3  | ConnectPacket | C→S | Initial connection handshake | High | Yes |

## Generated Call Packets (IDs 4-141)

Packets are registered in **alphabetical order** by class name. Some method names have variants (suffixed with `2`) for overloading.

| ID | Packet Class | Direction | Handler Method | Priority | Reliable |
|----|-------------|-----------|----------------|----------|----------|
| 4  | AdminRequestCallPacket | C→S | NetServer.adminRequest | Normal | Yes |
| 5  | AnnounceCallPacket | S→C | (handler TBD) | Normal | Yes |
| 6  | AssemblerDroneSpawnedCallPacket | S→C | UnitAssembler.assemblerDroneSpawned | Normal | Yes |
| 7  | AssemblerUnitSpawnedCallPacket | S→C | UnitAssembler.assemblerUnitSpawned | Normal | Yes |
| 8  | AutoDoorToggleCallPacket | S→C | AutoDoor.autoDoorToggle | Normal | Yes |
| 9  | BeginBreakCallPacket | S→C | Build.beginBreak | Normal | Yes |
| 10 | BeginPlaceCallPacket | S→C | Build.beginPlace | Normal | Yes |
| 11 | BlockSnapshotCallPacket | S→C | (snapshot packet) | Normal | **No** (unreliable) |
| 12 | BuildDestroyedCallPacket | S→C | Tile.buildDestroyed | Normal | Yes |
| 13 | BuildHealthUpdateCallPacket | S→C | (building sync) | Normal | Yes |
| 14 | BuildingControlSelectCallPacket | S→C | (building control) | Normal | Yes |
| 15 | ClearItemsCallPacket | S→C | (items management) | Normal | Yes |
| 16 | ClearObjectivesCallPacket | S→C | (objectives) | Normal | Yes |
| 17 | ClientBinaryPacketReliableCallPacket | C→S | (binary data) | Normal | Yes |
| 18 | ClientBinaryPacketUnreliableCallPacket | C→S | (binary data) | Normal | **No** |
| 19 | ClientLogicDataReliableCallPacket | C→S | (logic data) | Normal | Yes |
| 20 | ClientLogicDataUnreliableCallPacket | C→S | (logic data) | Normal | **No** |
| 21 | ClientPacketReliableCallPacket | C→S | (generic client) | Normal | Yes |
| 22 | ClientPacketUnreliableCallPacket | C→S | (generic client) | Normal | **No** |
| 23 | ClientSnapshotCallPacket | C→S | (client state) | Normal | **No** |
| 24 | CommandBuildingCallPacket | C→S | (building command) | Normal | Yes |
| 25 | CommandUnitsCallPacket | C→S | (unit command) | Normal | Yes |
| 26 | CompleteObjectiveCallPacket | S→C | (objectives) | Normal | Yes |
| 27 | ConnectCallPacket | C→S | (connection) | Normal | Yes |
| 28 | ConnectConfirmCallPacket | C→S | NetServer.connectConfirm | **High** | Yes |
| 29 | ConstructFinishCallPacket | S→C | (construction) | Normal | Yes |
| 30 | CreateBulletCallPacket | S→C | (bullet creation) | Normal | Yes |
| 31 | CreateMarkerCallPacket | S→C | (marker) | Normal | Yes |
| 32 | CreateWeatherCallPacket | S→C | (weather) | Normal | Yes |
| 33 | DebugStatusClientCallPacket | C→S | (debug) | Normal | Yes |
| 34 | DebugStatusClientUnreliableCallPacket | C→S | (debug) | Normal | **No** |
| 35 | DeconstructFinishCallPacket | S→C | (deconstruction) | Normal | Yes |
| 36 | DeletePlansCallPacket | C→S | (build plans) | Normal | Yes |
| 37 | DestroyPayloadCallPacket | S→C | (payload) | Normal | Yes |
| 38 | DropItemCallPacket | C→S | (item drop) | Normal | Yes |
| 39 | EffectCallPacket | S→C | (visual effect) | Normal | **No** |
| 40 | EffectCallPacket2 | S→C | (visual effect variant) | Normal | **No** |
| 41 | EffectReliableCallPacket | S→C | (visual effect) | Normal | Yes |
| 42 | EntitySnapshotCallPacket | S→C | (entity sync) | Normal | **No** |
| 43 | FollowUpMenuCallPacket | S→C | (UI menu) | Normal | Yes |
| 44 | GameOverCallPacket | S→C | (game end) | Normal | Yes |
| 45 | HiddenSnapshotCallPacket | S→C | (hidden sync) | Normal | **No** |
| 46 | HideFollowUpMenuCallPacket | S→C | (UI menu) | Normal | Yes |
| 47 | HideHudTextCallPacket | S→C | (UI) | Normal | Yes |
| 48 | InfoMessageCallPacket | S→C | (info display) | Normal | Yes |
| 49 | InfoPopupCallPacket | S→C | (UI popup) | Normal | **No** |
| 50 | InfoPopupReliableCallPacket | S→C | (UI popup) | Normal | Yes |
| 51 | InfoToastCallPacket | S→C | (UI toast) | Normal | Yes |
| 52 | KickCallPacket | S→C | (player kick) | Normal | Yes |
| 53 | KickCallPacket2 | S→C | (player kick variant) | Normal | Yes |
| 54 | LabelCallPacket | S→C | (world label) | Normal | **No** |
| 55 | LabelReliableCallPacket | S→C | (world label) | Normal | Yes |
| 56 | LandingPadLandedCallPacket | S→C | (landing pad) | Normal | Yes |
| 57 | LogicExplosionCallPacket | S→C | (logic effect) | Normal | Yes |
| 58 | MenuCallPacket | S→C | (UI menu) | Normal | Yes |
| 59 | MenuChooseCallPacket | C→S | (menu choice) | Normal | Yes |
| 60 | OpenURICallPacket | S→C | (open link) | Normal | Yes |
| 61 | PayloadDroppedCallPacket | S→C | (payload) | Normal | Yes |
| 62 | PickedBuildPayloadCallPacket | S→C | (payload) | Normal | Yes |
| 63 | PickedUnitPayloadCallPacket | S→C | (payload) | Normal | Yes |
| 64 | PingCallPacket | C→S | NetClient.ping | **High** | Yes |
| 65 | PingResponseCallPacket | S→C | (ping response) | **High** | Yes |
| 66 | PlayerDisconnectCallPacket | S→C | (player leave) | Normal | Yes |
| 67 | PlayerSpawnCallPacket | S→C | (player spawn) | Normal | Yes |
| 68 | RemoveMarkerCallPacket | S→C | (marker) | Normal | Yes |
| 69 | RemoveQueueBlockCallPacket | S→C | (build queue) | Normal | Yes |
| 70 | RemoveTileCallPacket | S→C | (tile removal) | Normal | Yes |
| 71 | RemoveWorldLabelCallPacket | S→C | (world label) | Normal | Yes |
| 72 | RequestBuildPayloadCallPacket | C→S | (payload request) | Normal | Yes |
| 73 | RequestDebugStatusCallPacket | C→S | (debug) | Normal | Yes |
| 74 | RequestDropPayloadCallPacket | C→S | (payload drop) | Normal | Yes |
| 75 | RequestItemCallPacket | C→S | (item request) | Normal | Yes |
| 76 | RequestUnitPayloadCallPacket | C→S | (payload request) | Normal | Yes |
| 77 | ResearchedCallPacket | S→C | (tech research) | Normal | Yes |
| 78 | RotateBlockCallPacket | C→S | (block rotation) | Normal | Yes |
| 79 | SectorCaptureCallPacket | S→C | (sector capture) | Normal | Yes |
| 80 | SendChatMessageCallPacket | C→S | NetClient.sendChatMessage | Normal | Yes |
| 81 | SendMessageCallPacket | S→C | (message display) | Normal | Yes |
| 82 | SendMessageCallPacket2 | S→C | (message variant) | Normal | Yes |
| 83 | ServerBinaryPacketReliableCallPacket | S→C | (binary data) | Normal | Yes |
| 84 | ServerBinaryPacketUnreliableCallPacket | S→C | (binary data) | Normal | **No** |
| 85 | ServerPacketReliableCallPacket | S→C | (generic server) | Normal | Yes |
| 86 | ServerPacketUnreliableCallPacket | S→C | (generic server) | Normal | **No** |
| 87 | SetCameraPositionCallPacket | S→C | (camera) | Normal | Yes |
| 88 | SetFlagCallPacket | S→C | (flag state) | Normal | Yes |
| 89 | SetFloorCallPacket | S→C | (tile floor) | Normal | Yes |
| 90 | SetHudTextCallPacket | S→C | (UI text) | Normal | **No** |
| 91 | SetHudTextReliableCallPacket | S→C | (UI text) | Normal | Yes |
| 92 | SetItemCallPacket | S→C | (item state) | Normal | Yes |
| 93 | SetMapAreaCallPacket | S→C | (map area) | Normal | Yes |
| 94 | SetObjectivesCallPacket | S→C | (objectives) | Normal | Yes |
| 95 | SetOverlayCallPacket | S→C | (tile overlay) | Normal | Yes |
| 96 | SetPlayerTeamEditorCallPacket | S→C | (editor team) | Normal | Yes |
| 97 | SetPositionCallPacket | S→C | (entity position) | Normal | Yes |
| 98 | SetRuleCallPacket | S→C | (game rule) | Normal | Yes |
| 99 | SetRulesCallPacket | S→C | (game rules) | Normal | Yes |
| 100 | SetTeamCallPacket | S→C | (team change) | Normal | Yes |
| 101 | SetTeamsCallPacket | S→C | (teams state) | Normal | Yes |
| 102 | SetTileCallPacket | S→C | (tile state) | Normal | Yes |
| 103 | SetTileBlocksCallPacket | S→C | (tile blocks) | Normal | Yes |
| 104 | SetTileFloorsCallPacket | S→C | (tile floors) | Normal | Yes |
| 105 | SetTileOverlaysCallPacket | S→C | (tile overlays) | Normal | Yes |
| 106 | SetUnitCommandCallPacket | S→C | (unit command) | Normal | Yes |
| 107 | SetUnitStanceCallPacket | S→C | (unit stance) | Normal | Yes |
| 108 | SoundCallPacket | S→C | (sound play) | Normal | **No** |
| 109 | SoundAtCallPacket | S→C | (positional sound) | Normal | **No** |
| 110 | SpawnEffectCallPacket | S→C | (spawn effect) | Normal | Yes |
| 111 | StateSnapshotCallPacket | S→C | (state sync) | Normal | **No** |
| 112 | SyncVariableCallPacket | S→C | (variable sync) | Normal | Yes |
| 113 | TakeItemsCallPacket | S→C | (items take) | Normal | Yes |
| 114 | TextInputCallPacket | S→C | (text input prompt) | Normal | Yes |
| 115 | TextInputCallPacket2 | S→C | (text input variant) | Normal | Yes |
| 116 | TextInputResultCallPacket | C→S | (text input result) | Normal | Yes |
| 117 | TileConfigCallPacket | C→S | (tile config) | Normal | Yes |
| 118 | TileTapCallPacket | C→S | (tile tap) | Normal | Yes |
| 119 | TraceInfoCallPacket | S→C | (trace info) | Normal | Yes |
| 120 | TransferInventoryCallPacket | S→C | (inventory transfer) | Normal | Yes |
| 121 | TransferItemEffectCallPacket | S→C | (item effect) | Normal | Yes |
| 122 | TransferItemToCallPacket | S→C | (item transfer) | Normal | Yes |
| 123 | TransferItemToUnitCallPacket | S→C | (unit item transfer) | Normal | Yes |
| 124 | UnitBlockSpawnCallPacket | S→C | (unit spawn) | Normal | Yes |
| 125 | UnitBuildingControlSelectCallPacket | C→S | (unit control) | Normal | Yes |
| 126 | UnitCapDeathCallPacket | S→C | (unit cap death) | Normal | Yes |
| 127 | UnitClearCallPacket | S→C | (unit clear) | Normal | Yes |
| 128 | UnitControlCallPacket | C→S | (unit control) | Normal | Yes |
| 129 | UnitDeathCallPacket | S→C | (unit death) | Normal | Yes |
| 130 | UnitDespawnCallPacket | S→C | (unit despawn) | Normal | Yes |
| 131 | UnitDestroyCallPacket | S→C | (unit destroy) | Normal | Yes |
| 132 | UnitEnteredPayloadCallPacket | S→C | (unit payload) | Normal | Yes |
| 133 | UnitEnvDeathCallPacket | S→C | (environmental death) | Normal | Yes |
| 134 | UnitSpawnCallPacket | S→C | (unit spawn) | Normal | Yes |
| 135 | UnitTetherBlockSpawnedCallPacket | S→C | (tether spawn) | Normal | Yes |
| 136 | UpdateGameOverCallPacket | S→C | (game over update) | Normal | Yes |
| 137 | UpdateMarkerCallPacket | S→C | (marker update) | Normal | Yes |
| 138 | UpdateMarkerTextCallPacket | S→C | (marker text) | Normal | Yes |
| 139 | UpdateMarkerTextureCallPacket | S→C | (marker texture) | Normal | Yes |
| 140 | WarningToastCallPacket | S→C | (warning toast) | Normal | Yes |
| 141 | WorldDataBeginCallPacket | S→C | (world data start) | Normal | Yes |

## Packet Structure Pattern

All generated packets follow this structure:

```java
public class XxxCallPacket extends Packet {
    private byte[] DATA = NODATA;

    // Packet fields
    public FieldType fieldName;

    @Override
    public void write(Writes WRITE) {
        // Serialize fields using TypeIO or Writes methods
    }

    @Override
    public void read(Reads READ, int LENGTH) {
        DATA = READ.b(LENGTH);  // Store raw bytes
    }

    @Override
    public void handled() {
        BAIS.setBytes(DATA);    // Set up byte stream
        // Deserialize fields from READ
    }

    @Override
    public void handleServer(NetConnection con) {
        // Client→Server handler
    }

    // OR

    @Override
    public void handleClient() {
        // Server→Client handler
    }
}
```

## Key Observations

1. **Two-Phase Deserialization**: `read()` stores raw bytes, `handled()` deserializes them (thread safety)
2. **Direction Indicators**:
   - `handleServer()` = Client→Server (C→S)
   - `handleClient()` = Server→Client (S→C)
3. **Priority Levels**: Low (0), Normal (1), High (2)
4. **Reliability**: Most packets are reliable (TCP), some are unreliable (UDP) for performance
5. **Snapshot Packets**: Frequently sent state sync packets use unreliable delivery
6. **Alphabetical Registration**: Generated packets MUST maintain alphabetical order for ID stability

## Next Steps

- [ ] Extract field definitions for each packet
- [ ] Document TypeIO serialization methods
- [ ] Map packet flows during connection lifecycle
- [ ] Identify critical handshake sequence
