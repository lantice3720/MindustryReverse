# Mindustry Serialization Framework

**Version**: v152.2
**Last Updated**: 2025-10-06

## Overview

Mindustry uses a custom binary serialization framework built on three layers:
1. **Reads/Writes** (Arc) - Low-level primitive I/O wrappers
2. **TypeIO** (Mindustry) - Game-specific type serialization
3. **Packet.read/write** - Packet-level serialization

All serialization is **thread-safe** and uses **big-endian byte order** (Java default).

---

## Layer 1: Reads/Writes Primitives (Arc Framework)

### Writes Interface (`arc.util.io.Writes`)

Wrapper around `DataOutput` that removes IOException boilerplate.

| Method | Parameters | Description | Wire Format |
|--------|-----------|-------------|-------------|
| `b(int)` | byte value | Write byte | 1 byte |
| `s(int)` | short value | Write short | 2 bytes, big-endian |
| `i(int)` | int value | Write int | 4 bytes, big-endian |
| `l(long)` | long value | Write long | 8 bytes, big-endian |
| `f(float)` | float value | Write float | 4 bytes, IEEE 754 |
| `d(double)` | double value | Write double | 8 bytes, IEEE 754 |
| `bool(boolean)` | boolean value | Write boolean | 1 byte (0x00 or 0x01) |
| `b(byte[])` | byte array | Write byte array | N bytes |
| `str(String)` | string | Write UTF string | [Java DataOutput.writeUTF format](#string-encoding) |

### Reads Interface (`arc.util.io.Reads`)

Wrapper around `DataInput` that removes IOException boilerplate.

| Method | Returns | Description | Wire Format |
|--------|---------|-------------|-------------|
| `b()` | byte | Read signed byte | 1 byte |
| `ub()` | int | Read unsigned byte | 1 byte (0-255) |
| `s()` | short | Read signed short | 2 bytes, big-endian |
| `us()` | int | Read unsigned short | 2 bytes (0-65535) |
| `i()` | int | Read int | 4 bytes, big-endian |
| `l()` | long | Read long | 8 bytes, big-endian |
| `f()` | float | Read float | 4 bytes, IEEE 754 |
| `d()` | double | Read double | 8 bytes, IEEE 754 |
| `bool()` | boolean | Read boolean | 1 byte (false=0, true=!0) |
| `b(int)` | byte[] | Allocate & read bytes | N bytes |
| `b(byte[])` | byte[] | Read into array | N bytes |
| `str()` | String | Read UTF string | [Java DataOutput.writeUTF format](#string-encoding) |
| `skip(int)` | void | Skip N bytes | - |

---

## Layer 2: TypeIO Custom Types (`mindustry.io.TypeIO`)

### String Encoding

**Custom nullable string format** (NOT Java UTF):

```
Write:
  if (string != null):
    byte 0x01
    Java UTF string (DataOutput.writeUTF)
  else:
    byte 0x00

Read:
  byte exists = read()
  if (exists != 0):
    return readUTF()
  else:
    return null
```

**Length-prefixed format** (ByteBuffer variant):
```
Write:
  short length (-1 for null, or byte count)
  byte[] UTF-8 bytes

Read:
  short length
  if (length == -1): return null
  else: read and decode bytes
```

### Polymorphic Object Serialization

`writeObject(Writes, Object)` uses **type-tagged format**:

```
byte type_id
[type-specific data]
```

| Type ID | Java Type | Serialization Format |
|---------|-----------|---------------------|
| 0 | null | (no data) |
| 1 | Integer | int (4 bytes) |
| 2 | Long | long (8 bytes) |
| 3 | Float | float (4 bytes) |
| 4 | String | TypeIO.writeString format |
| 5 | Content | byte contentType.ordinal + short id |
| 6 | IntSeq | short size + int[] array |
| 7 | Point2 | int x + int y |
| 8 | Point2[] | byte length + int[] packed |
| 9 | TechNode | byte contentType + short id |
| 10 | Boolean | boolean (1 byte) |
| 11 | Double | double (8 bytes) |
| 12 | Building/BuildingBox | int position |
| 13 | LAccess | short ordinal |
| 14 | byte[] | int length + byte[] data |
| 16 | boolean[] | int length + boolean[] data |
| 17 | Unit/UnitBox | int unit_id |
| 18 | Vec2[] | short length + (float x, float y)[] |
| 19 | Vec2 | float x + float y |
| 20 | Team | byte team_id |
| 21 | int[] | TypeIO.writeInts format |
| 22 | Object[] | int length + recursive writeObject[] |
| 23 | UnitCommand | short command_id |

**Note**: Type 15 is reserved but unused.

### Game Type Serialization

| Method | Type | Wire Format |
|--------|------|-------------|
| `writeBlock` | Block | short block_id |
| `writeItem` | Item | short item_id (-1 for null) |
| `writeLiquid` | Liquid | short liquid_id (-1 for null) |
| `writeTeam` | Team | byte team_id (0 for null) |
| `writeTile` | Tile | int packed_position |
| `writeBuilding` | Building | int position (-1 for null) |
| `writeUnit` | Unit | byte type (0=null, 1=BlockUnit, 2=Unit) + int id/pos |
| `writeEffect` | Effect | short effect_id |
| `writeSound` | Sound | short sound_id |
| `writeWeather` | Weather | short weather_id (-1 for null) |
| `writeBulletType` | BulletType | short bullet_id |
| `writeUnitType` | UnitType | short type_id |
| `writeContent` | Content | byte contentType + short id |
| `writeColor` | Color | int rgba() |
| `writeVec2` | Vec2 | float x + float y |
| `writeVecNullable` | Vec2? | float x + float y (NaN for null) |

### Complex Type Serialization

#### BuildPlan
```
byte breaking (0=place, 1=break)
int packed_position
if (!breaking):
  short block_id
  byte rotation
  byte has_config (always 1)
  Object config (writeObject)
```

#### Rules
```
int json_byte_length
byte[] json_utf8_bytes
```

#### UnitController
```
byte controller_type
  0: Player -> int player_id
  2: Generic AI (no data)
  3: LogicAI -> int building_pos
  5: AssemblerAI (no data)
  9: CommandAI (complex, see TypeIO.java:519-573)
```

#### StatusEntry
```
short effect_id
float time
if (effect.dynamic):
  byte flags (bitmap of which multipliers are set)
  [conditional floats based on flags]
```

#### WeaponMount[]
```
byte mount_count
for each mount:
  byte state (bit0=shoot, bit1=rotate)
  float aim_x
  float aim_y
```

---

## Layer 3: Packet Wire Format

### Transport Layer Envelope

Every packet on the wire follows this format:

```
byte packet_id
short uncompressed_length (unsigned, 0-65535)
byte compression_flag (0=none, 1=LZ4)

if (compression_flag == 0):
  byte[uncompressed_length] raw_packet_data
else:
  byte[] lz4_compressed_data
  [decompresses to uncompressed_length bytes]
```

### Packet Deserialization Flow

1. **Network Thread** (`PacketSerializer.read`):
   - Read packet_id, length, compression
   - Decompress if needed (LZ4)
   - Create packet instance via `Net.newPacket(id)`
   - Call `packet.read(Reads, length)` - stores raw bytes

2. **Game Thread** (`Net.handleClientReceived/handleServerReceived`):
   - Call `packet.handled()` - deserializes from stored bytes
   - Call handler: `packet.handleClient()` or `packet.handleServer(con)`

### Two-Phase Deserialization Pattern

Generated packets use a thread-safe two-phase read:

```java
// Phase 1: Network thread - store raw bytes
@Override
public void read(Reads READ, int LENGTH) {
    DATA = READ.b(LENGTH);  // Store entire packet
}

// Phase 2: Game thread - deserialize fields
@Override
public void handled() {
    BAIS.setBytes(DATA);    // Prepare byte stream
    field1 = READ.i();      // Deserialize fields
    field2 = TypeIO.readString(READ);
    // ...
}
```

**Rationale**: Network I/O happens on a separate thread. Deserialization must happen on the game thread to safely access game state.

### Packet Write Format

```java
@Override
public void write(Writes WRITE) {
    WRITE.i(field1);
    TypeIO.writeString(WRITE, field2);
    // ... serialize all fields
}
```

The PacketSerializer automatically wraps this with the envelope (ID, length, compression).

---

## Special Cases

### Streaming Large Data

For large transfers (world state, etc.), Mindustry uses chunked streaming:

1. **StreamBegin** (ID 0): Announces stream
   - int stream_id
   - int total_bytes
   - byte stream_type

2. **StreamChunk** (ID 1): Data chunk
   - int stream_id
   - short data_length
   - byte[] data

3. **Reassembly**: Client buffers chunks until `total_bytes` received, then processes the complete stream.

### Framework Messages

Packet ID `-2` (0xFE) indicates Arc networking framework message (not a game packet). Used for low-level connection management.

---

## Compression

- **Algorithm**: LZ4 (fast compression/decompression)
- **Threshold**: Packets are compressed if beneficial (implementation detail in PacketSerializer)
- **Libraries**:
  - `net.jpountz.lz4.LZ4Compressor` (write)
  - `net.jpountz.lz4.LZ4FastDecompressor` (read)

---

## Endianness & Encoding

- **Byte Order**: Big-endian (Java/network byte order)
- **String Encoding**: UTF-8 (via Java DataOutput.writeUTF format)
- **Boolean**: Single byte (0x00 = false, 0x01 = true)
- **Null Handling**: Type-specific (strings use 0x00 prefix, content IDs use -1, etc.)

---

## Implementation Notes

### Thread Safety
- TypeIO methods are all static and stateless (thread-safe)
- Generated packets use thread-local buffers (`ThreadLocal<ByteBuffer>`)
- Two-phase deserialization isolates network I/O from game logic

### Versioning
- No explicit protocol version field in packets
- Version check happens during connection handshake (ConnectPacket contains `Version.build`)
- Breaking changes require client/server version match

### Error Handling
- Malformed packets throw `RuntimeException` (wraps IOException)
- Invalid content IDs may return null or throw
- Buffer overflows prevented by length prefixes

---

## Validation & Testing

For Rust implementation, validate:
1. ✅ Primitive serialization matches Java byte order
2. ✅ String encoding follows TypeIO.writeString format (NOT Java writeUTF for custom nullable)
3. ✅ Type-tagged object serialization uses correct type IDs
4. ✅ LZ4 compression is compatible with Java implementation
5. ✅ Two-phase packet deserialization pattern (if multithreaded)
6. ✅ Content ID resolution (requires content registry)

**Recommended**: Capture real packets from Java client/server to verify byte-for-byte compatibility.

---

## Next Steps

- [ ] Document packet-specific field serialization
- [ ] Extract connection handshake sequence
- [ ] Map content ID resolution mechanism
- [ ] Document entity synchronization packets (snapshots)
