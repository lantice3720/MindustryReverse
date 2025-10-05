# Packet: [Packet Name]

## Overview
Brief description of the packet's purpose and when it's used.

## Basic Information

- **Packet ID**: `[numeric ID]` (or identifier constant)
- **Direction**: `Client → Server` / `Server → Client` / `Bidirectional`
- **Generated Class**: `mindustry.gen.[ClassName]` (if applicable)
- **Source Reference**: `path/to/file.java:line_number`

## Trigger Conditions

When is this packet sent? Be specific about game events or conditions that trigger it.

Examples:
- Player performs action X
- Server tick reaches state Y
- Connection state changes to Z
- Response to packet ABC

## Packet Structure

### Fields

| Field Name | Type | Size (bytes) | Description |
|------------|------|--------------|-------------|
| field1     | int  | 4            | Description of field1 |
| field2     | String | variable  | Description of field2 |
| field3     | boolean | 1         | Description of field3 |

### Serialization Details

Describe the exact byte-level serialization:
- Byte order (big-endian/little-endian)
- String encoding (UTF-8, etc.)
- Compression applied
- Bit packing details
- Variable-length encoding
- Any custom serialization logic

```
Example byte layout:
[4 bytes: packet ID]
[4 bytes: field1 (int)]
[2 bytes: string length]
[N bytes: string data (UTF-8)]
[1 byte: boolean flag]
```

### Code Reference

```java
// Include relevant serialization code snippet
// From: path/to/file.java:line_number

public void write(Writes write) {
    write.i(field1);
    write.str(field2);
    write.bool(field3);
}

public void read(Reads read) {
    field1 = read.i();
    field2 = read.str();
    field3 = read.bool();
}
```

## Handler Logic

### Receiver Behavior

What does the receiver (client/server) do when this packet arrives?

**Entry Point**: `path/to/handler.java:line_number`

**Steps**:
1. Validate incoming data
2. Update game state
3. Trigger side effects
4. Send response packets (if any)

**Pseudocode**:
```
function handlePacket(packet):
    if not validateData(packet):
        return error

    updateState(packet.field1, packet.field2)

    if packet.field3:
        triggerEvent()
        sendResponsePacket()
```

### State Mutations

List all state changes this packet causes:
- World state modifications
- Player state updates
- Entity creations/deletions
- Flag changes

### Side Effects

- Network: Other packets sent as a result
- Game Logic: Events triggered, timers started, etc.
- Validation: Checks performed, error conditions

## Related Packets

List packets that are:
- Sent in response to this packet
- Precede this packet in typical flows
- Share similar structure or purpose

Examples:
- `ConnectPacket` → `ConnectConfirmPacket`
- Related to the same game system

## Packet Flow Examples

### Example 1: [Scenario Name]
```
Client                           Server
  |                                |
  |-- SomePacket ----------------->|
  |                                | (process)
  |<-- ResponsePacket -------------|
  |                                |
```

Description of what happens in this scenario.

### Example 2: [Another Scenario]
[Similar format]

## Validation & Security

- Client-side validation before sending
- Server-side validation on receipt
- Anti-cheat considerations
- Rate limiting
- Permission checks

## Constants & Configuration

List any constants, magic numbers, or config values related to this packet:
- Maximum field values
- Default values
- Timeouts
- Limits

## Edge Cases & Special Behaviors

Document unusual behaviors, edge cases, or gotchas:
- What happens if field X is null/empty?
- Behavior differences between game modes
- Backwards compatibility concerns
- Known bugs or quirks

## Packet Capture Examples

Include hex dumps or decoded packet captures if available:

```
[Capture from: scenario description]
Hex: 00 01 02 03 ...
Decoded:
  - Packet ID: 42
  - field1: 12345
  - field2: "example"
  - field3: true
```

## Implementation Notes for Rust

Hints for the implementation team (without prescribing design):
- Performance considerations
- Memory layout suggestions
- Potential optimization opportunities
- Compatibility notes

**Note**: These are suggestions only. Implementation team has full freedom in design decisions.

## Version & Change History

- **Analyzed Version**: v152.2-14-g94fc6482e
- **Analysis Date**: YYYY-MM-DD
- **Analyst**: [Name/AI]
- **Status**: Draft / In Review / Validated / Complete

### Known Version Differences
List any known changes in this packet across Mindustry versions (if applicable).

## References

- Source files analyzed
- Related documentation
- Packet capture files
- Forum posts or issue discussions
