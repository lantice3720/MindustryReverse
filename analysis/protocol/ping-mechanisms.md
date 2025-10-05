# Mindustry Ping Mechanisms - Deep Dive

**Version**: v152.2
**Date**: 2025-10-06

## Overview

Mindustry has **TWO distinct "ping" mechanisms**:
1. **UDP Server Discovery** - For server list refresh (NO TCP connection)
2. **In-Game Ping/Pong** - For latency measurement during gameplay (TCP-based)

---

## 1. UDP Server Discovery (Server List Ping)

### Purpose
- Discover servers on LAN or query specific server address
- Get server info without establishing full connection
- Display in server browser with latency

### Protocol: UDP Datagram Exchange

**Location**: `ArcNetProvider.java:255-270`

#### Request (Client → Server)

```
UDP Port: 6567 (default Mindustry port)
Payload: 0xFE 0x01 (2 bytes)
```

**Hex breakdown**:
- `0xFE` (-2 signed) = Framework message marker
- `0x01` = Discovery request type

**Code**:
```java
socket.send(new DatagramPacket(new byte[]{-2, 1}, 2,
    InetAddress.getByName(address), port));
```

#### Response (Server → Client)

**Payload**: Server data structure (49+ bytes)

**Format** (`NetworkIO.writeServerData()`):
```
byte    name_length           (1 byte)
byte[]  server_name           (UTF-8, max 100 bytes, truncated if longer)
byte    map_length            (1 byte)
byte[]  map_name              (UTF-8, max 64 bytes)
int     player_count          (4 bytes)
int     current_wave          (4 bytes)
int     version_build         (4 bytes - e.g. 152 for v152.2)
byte    vertype_length        (1 byte)
byte[]  version_type          (UTF-8, max 32 bytes - e.g. "official")
byte    gamemode_ordinal      (1 byte - 0=survival, 1=sandbox, 2=attack, etc.)
int     player_limit          (4 bytes - 0 for unlimited)
byte    description_length    (1 byte)
byte[]  description           (UTF-8, max 100 bytes)
byte    modename_length       (1 byte)
byte[]  custom_mode_name      (UTF-8, max 50 bytes - empty if default)
short   server_port           (2 bytes - actual listening port)
```

**Total Size**: ~49+ bytes (variable due to string lengths)

#### Packet Capture Analysis

**Frame 1 (Client Request)**:
```
UDP payload: fe01
Source: 192.168.0.3:61467
Dest: 14.7.189.68:6567
```

**Frame 4 (Server Response)**:
```
UDP payload (49 bytes):
06 53 65 72 76 65 72    // name_length=6, "Server"
06 44 6f 6d 61 69 6e    // map_length=6, "Domain"
00 00 00 00             // player_count=0
00 00 00 01             // wave=1
00 00 66 c0             // version=26304 (0x66C0)
0d                      // vertype_length=13
62 6c 65 65 64 69 6e 67 2d 65 64 67 65  // "bleeding-edge"
00                      // gamemode=0 (survival)
00 00 00 1e             // player_limit=30
00                      // description_length=0 (empty)
00                      // modename_length=0 (empty)
19 a7                   // port=6567 (0x19A7)
```

**Decoded Server Info**:
- Server Name: "Server"
- Map: "Domain"
- Players: 0/30
- Wave: 1
- Version: 26304 (0x66C0 = 26304, but this seems wrong - need to verify byte order)
- Version Type: "bleeding-edge"
- Mode: Survival
- Port: 6567

**Note**: The version field decoding looks suspicious. Let me check the actual encoding...

Actually, looking at `writeServerData()`:
```java
buffer.putInt(Version.build);  // Standard Java int, big-endian
```

So `00 00 66 c0` = 0x000066C0 = **26,304 decimal**. But v152.2 should be build 152...

**WAIT** - Let me re-examine. The hex shows:
```
00 00 66 c0
```
If this is big-endian int: 0x000066C0 = 26304
If the version is actually at a different offset... let me recount the bytes.

Looking at the full payload structure:
```
Offset  Hex                 Meaning
------  ---                 -------
0       06                  name_length = 6
1-6     53 65 72 76 65 72   "Server"
7       06                  map_length = 6
8-13    44 6f 6d 61 69 6e   "Domain"
14-17   00 00 00 00         player_count = 0
18-21   00 00 00 01         wave = 1
22-25   00 00 66 c0         version = ???
```

Hmm, `00 00 66 c0` = 26304 in big-endian. This doesn't match v152.2.

**Hypothesis**: This might be a test/mock server, or the version encoding is different. Let me note this as an area needing validation.

#### Latency Calculation

```java
long time = Time.millis();
// ... send packet ...
// ... receive response ...
int ping = (int)Time.timeSinceMillis(time);
```

**RTT measured from**:
- Start: Just before `socket.send()`
- End: After `socket.receive()`

**Displayed in server list as**: Round-trip time in milliseconds

#### Multicast Discovery

For LAN server discovery:
```java
client.discoverHosts(port, multicastGroup, multicastPort, 3000, callback);
```

- **Multicast Group**: Configured in `ArcNetProvider`
- **Multicast Port**: Configured in `ArcNetProvider`
- **Timeout**: 3000ms
- **Broadcast**: Same `0xFE 0x01` packet to multicast address

---

## 2. In-Game Ping/Pong (Latency Measurement)

### Purpose
- Measure round-trip time during active game session
- Display player latency in HUD
- Requires active TCP connection

### Packet IDs
- **PingCallPacket**: ID 64 (0x40)
- **PingResponseCallPacket**: ID 65 (0x41)

### Protocol Flow

#### Step 1: Client Sends Ping (ID 64)

**Packet Structure**:
```
[TCP Packet Envelope]
byte   packet_id = 0x40        (1 byte)
short  length                  (2 bytes)
byte   compression             (1 byte)
[Packet Data]
long   timestamp               (8 bytes - client's Time.millis())
```

**Generated Code** (`PingCallPacket.java`):
```java
@Override
public void write(Writes WRITE) {
    WRITE.l(time);  // 8-byte long timestamp
}

@Override
public int getPriority() {
    return 2;  // HIGH priority (processed immediately)
}
```

**Trigger**: Client sends periodically or on demand

#### Step 2: Server Handles & Echoes (ID 65)

**Server Handler** (`PingCallPacket.handleServer`):
```java
@Override
public void handleServer(NetConnection con) {
    if(con.player == null || con.kicked) {
        return;
    }
    Player player = con.player;
    NetClient.ping(player, time);  // Echoes timestamp back
}
```

**Echo Implementation** (`NetClient.java:327-330`):
```java
@Remote(targets = Loc.client, priority = PacketPriority.high)
public static void ping(Player player, long time){
    Call.pingResponse(player.con, time);
}
```

**Response Packet Structure** (ID 65):
```
[TCP Packet Envelope]
byte   packet_id = 0x41        (1 byte)
short  length                  (2 bytes)
byte   compression             (1 byte)
[Packet Data]
long   timestamp               (8 bytes - SAME timestamp from request)
```

#### Step 3: Client Receives & Calculates Latency

**Client Handler** (`PingResponseCallPacket.handleClient`):
```java
@Override
public void handleClient() {
    NetClient.pingResponse(time);
}
```

**Latency Calculation** (`NetClient.java:332-335`):
```java
@Remote(variants = Variant.one)
public static void pingResponse(long time){
    netClient.ping = Time.timeSinceMillis(time);
}
```

**Formula**:
```
latency_ms = current_time_ms - echoed_timestamp_ms
```

### Key Characteristics

1. **High Priority**: Both packets have `priority = 2` (HIGH)
   - Processed immediately even if client not fully loaded
   - Bypasses normal packet queue

2. **Timestamp Echo**: Server doesn't generate new timestamp, just echoes client's
   - No clock synchronization needed
   - Works even with time drift between client/server

3. **Player Association**: Ping requires active player connection
   - Handler checks `con.player != null && !con.kicked`
   - No ping during connection handshake phase

4. **Direction**: Always **Client → Server → Client**
   - Never Server → Client → Server

### Display

**Location**: HUD fragment (`HudFragment.java:430`)
```java
info.label(() -> ping.get(netClient.getPing()))
    .visible(net::client)
```

**Getter** (`NetClient.java:623-625`):
```java
public int getPing(){
    return (int)ping;
}
```

---

## Comparison: Discovery vs In-Game Ping

| Aspect | UDP Discovery | In-Game Ping/Pong |
|--------|---------------|-------------------|
| **Protocol** | UDP | TCP |
| **Connection** | None required | Active game session |
| **Purpose** | Server info + latency | Measure RTT during play |
| **Packet Type** | Framework message (0xFE01) | Game packets (64, 65) |
| **Data Size** | 2 bytes request, ~49+ bytes response | 8 bytes each direction |
| **Frequency** | On-demand (refresh button) | Periodic during gameplay |
| **Priority** | N/A | High (priority 2) |
| **Timeout** | 2000ms (socket timeout) | N/A (TCP guarantees delivery) |
| **Compression** | No | Yes (via PacketSerializer) |

---

## Implementation Notes for Rust Server

### UDP Discovery Response

**Critical**:
1. ✅ Must respond on UDP port 6567 (or configured port)
2. ✅ Must format response exactly as `NetworkIO.writeServerData()`
3. ✅ String lengths are **byte counts**, not character counts (UTF-8 encoding matters)
4. ✅ Truncate strings that exceed max length (100/64/50/32 bytes)
5. ✅ All integers are **big-endian** (network byte order)

**Validation**:
- Test with Java client server browser
- Verify version number displays correctly
- Check player count updates in real-time

### In-Game Ping/Pong

**Critical**:
1. ✅ Echo timestamp exactly (don't modify)
2. ✅ Check `player != null && !kicked` before responding
3. ✅ Use high priority (process immediately)
4. ✅ Timestamp is 64-bit signed long (milliseconds since epoch)

**Edge Cases**:
- Client sends ping before player fully initialized → Drop silently
- Client disconnects between ping and pong → No crash
- Timestamp overflow (very long-running client) → Still works (unsigned math)

---

## DNS SRV Record Support

**Feature**: Automatic SRV record lookup for default port (6567)

**Code** (`ArcNetProvider.java:247-252`):
```java
if(port == Vars.port){
    for(var record : ArcDns.getSrvRecords("_mindustry._tcp." + address)){
        try{
            var host = pingHostImpl(record.target, record.port);
            // ...
```

**DNS Query**: `_mindustry._tcp.example.com`

**Use Case**:
- Allow `server.example.com` instead of `server.example.com:6567`
- SRV record points to actual server:port
- Falls back to direct ping if SRV lookup fails

**For Rust Implementation**: Optional feature, low priority

---

## Packet Capture Reference

**File**: `analysis/whiteboard/packet_captures/Ping_on_server_list.txt`

**Observed Behavior**:
- Frame 1: Client sends `0xFE01` to 14.7.189.68:6567
- Frame 2: Router NAT forwards to local 192.168.0.1 (?)
- Frame 3: Local server responds with 49-byte payload
- Frame 4: Remote server responds with same 49-byte payload

**Questions for Validation**:
1. Why does version decode as 26304 instead of 152?
   - Possible mock server?
   - Different version encoding?
   - Need to check with real v152.2 server

2. Frame 2 appears to be NAT-related, not actual server response

---

## Next Steps

- [ ] Validate version encoding with live v152.2 server
- [ ] Capture in-game ping/pong packets (requires full connection)
- [ ] Document multicast discovery format
- [ ] Test SRV record resolution behavior