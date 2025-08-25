# Chapter 10: Subtitle Protocols

In the previous chapter, [Presentation Configurations](09_presentation_configurations_.md), we explored how high-level settings like font size, transparency, and timing adjustments are managed to ensure optimal subtitle and teletext rendering. Building on that, this chapter focuses on **Subtitle Protocols**, which handle protocol-level operations for subtitle data transport and synchronization across formats such as WebVTT, TTML, and DVB subtitles.

---

## Introduction

Subtitle Protocols are critical for managing the transport and synchronization of subtitle data. In modern applications, subtitle data is often transmitted over various protocols or embedded within video streams. These protocols define how subtitle data is encoded, decoded, and synchronized with video playback.

### Motivation

Consider a streaming application that supports multiple subtitle formats like WebVTT, TTML, and DVB subtitles. Each format has its own way of encoding and transmitting data. For example:
- **WebVTT** subtitles rely on timestamp-based synchronization.
- **TTML** subtitles use XML-based structures for timing and styling.
- **DVB subtitles** involve graphical data packets transmitted over video streams.

The **Subtitle Protocols** abstraction in `subtec-app` ensures that data from these formats is correctly parsed, validated, and synchronized with video playback. It provides a unified interface for handling diverse subtitle protocols while abstracting away the complexities of individual formats.

---

## Key Concepts

### 1. **Packet Handling**
Subtitle data is transported as packets, which contain metadata (e.g., type, size, counter) and payload (e.g., subtitle content). The abstraction ensures packets are parsed correctly and validates their structure.

### 2. **Synchronization**
Synchronization ensures that subtitle data appears at the correct time during video playback. This involves comparing timestamps, validating packet counters, and maintaining consistent timing across formats.

### 3. **Protocol-Specific Parsing**
Each subtitle protocol (e.g., WebVTT, TTML, DVB) has its own way of encoding data. The abstraction includes specialized parsers for decoding and validating data based on the protocol type.

---

## How to Use Subtitle Protocols

### Step 1: Parse a Packet
To parse subtitle data, first create a packet object and call the `parse` method with raw data.

#### Example Code:
```cpp
Packet packet;
bool isValid = packet.parse(dataBufferPtr);
```

**Explanation**:
- `Packet`: Represents a single subtitle packet.
- `dataBufferPtr`: A pointer to the raw data buffer containing the subtitle packet.
- `parse`: Validates the packet structure and extracts metadata (e.g., type, size, counter). Returns `true` if the packet is valid.

---

### Step 2: Validate Packet Type
Ensure the packet type matches the expected subtitle protocol (e.g., TTML, WebVTT).

#### Example Code:
```cpp
if (packet.getType(dataBuffer) == Packet::Type::WEBVTT_DATA) {
    // Handle WebVTT packet
}
```

**Explanation**:
- `getType`: Determines the type of the packet (e.g., WebVTT, TTML, DVB).
- If the type matches `WEBVTT_DATA`, the application processes it as a WebVTT packet.

---

### Step 3: Extract Payload Data
Extract the content of the subtitle packet after validation.

#### Example Code:
```cpp
std::uint32_t packetSize = packet.getSize();
std::uint32_t counter = packet.getCounter();
```

**Explanation**:
- `getSize`: Retrieves the size of the payload within the packet.
- `getCounter`: Retrieves the counter used for synchronization.

---

## Internal Implementation

### Step-by-Step Workflow: Parsing a Subtitle Packet

Below is an overview of how the abstraction processes subtitle packets internally:

```mermaid
sequenceDiagram
    participant App as Application
    participant Packet as Packet
    participant Buffer as BufferReader
    participant Protocol as Protocol Handler
    
    App->>Packet: Create Packet
    App->>Packet: Parse Data Buffer
    Packet->>Buffer: Extract Type, Counter, and Size
    Packet->>Protocol: Validate and Parse Payload
    Protocol-->>Packet: Return Validity
    Packet-->>App: Provide Parsing Result
```

**Explanation**:
1. The application creates a packet and passes a data buffer for parsing.
2. The packet abstraction extracts metadata (type, counter, size) using a buffer reader.
3. The protocol-specific handler validates and parses the payload.
4. The result of parsing is returned to the application for further processing.

---

### Code References

#### 1. Parsing a Packet
File: `subttxrend-protocol/src/Packet.cpp`

The `parse` method extracts metadata from the data buffer and validates the packet structure.

#### Example Code:
```cpp
bool Packet::parse(common::DataBufferPtr dataBuffer) {
    BufferReader bufferReader(Buffer(dataBuffer->data(), dataBuffer->size()));
    if (!bufferReader.extractLeUint32(m_type)) return false;
    if (!bufferReader.extractLeUint32(m_counter)) return false;
    if (!bufferReader.extractLeUint32(m_size)) return false;
    return true;
}
```

**Explanation**:
- `extractLeUint32`: Reads 4 bytes from the buffer as a little-endian integer.
- Metadata (type, counter, size) is extracted and validated.

---

#### 2. Validating Packet Type
File: `subttxrend-protocol/src/Packet.cpp`

The `getType` method determines the protocol type of a packet.

#### Example Code:
```cpp
Packet::Type Packet::getType(const common::DataBuffer& dataBuffer) {
    return static_cast<Packet::Type>(extractType(Buffer(dataBuffer.data(), dataBuffer.size())));
}
```

**Explanation**:
- `extractType`: Reads the type field from the data buffer.
- The type is cast to the appropriate enum value (e.g., `WEBVTT_DATA`, `TTML_DATA`).

---

#### 3. Handling WebVTT-Specific Packets
File: `subttxrend-protocol/src/PacketWebvttTimestamp.cpp`

The `parseDataHeader` method parses WebVTT-specific packet data.

#### Example Code:
```cpp
bool PacketWebvttTimestamp::parseDataHeader(BufferReader& bufferReader) {
    if (!bufferReader.extractLeUint64(m_timestamp)) return false;
    return true;
}
```

**Explanation**:
- `extractLeUint64`: Reads an 8-byte timestamp from the buffer.
- The timestamp is stored for synchronization purposes.

---

## Summary

In this chapter, we explored **Subtitle Protocols**, an abstraction that handles the transport and synchronization of subtitle data across formats like WebVTT, TTML, and DVB. We learned how packets are parsed, validated, and processed, ensuring seamless subtitle rendering.

In the next chapter, we will explore [Teletext Row and Page Parsing](11_teletext_row_and_page_parsing_.md), which focuses on parsing teletext data for page-based rendering.

[Next Chapter: Teletext Row and Page Parsing](11_teletext_row_and_page_parsing_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)