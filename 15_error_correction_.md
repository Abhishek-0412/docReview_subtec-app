# Chapter 15: Error Correction

In the previous chapter, [Hamming Decoder](14_hamming_decoder_.md), we explored how Hamming codes are used to detect and correct errors in transmitted teletext data. This chapter builds upon that foundation and delves into **Error Correction**, a broader abstraction that integrates multiple error detection and correction techniques, including Hamming codes, to ensure data integrity throughout the teletext system.

---

## Introduction

Error correction is a critical aspect of the teletext system, ensuring that data transmitted over noisy broadcast channels is received accurately. Teletext data, like captions, subtitles, or navigation links, can often be corrupted due to interference during transmission. This corruption can lead to unreadable pages, incorrect navigation, or missing content.

The **Error Correction** abstraction in the `subtec-app` project mitigates these issues by using advanced techniques to detect and correct errors before the data is processed further. It ensures that the system delivers reliable and accurate teletext content to users.

### Motivation

Consider a scenario where a user is navigating a teletext-enabled television service to view a weather update page. The teletext data for this page is transmitted in packets, but due to interference, some bits are flipped, causing errors. Without error correction, the page might display garbled text or fail to load altogether. 

The **Error Correction** abstraction ensures:
1. Errors in teletext packets are detected and, where possible, corrected.
2. The corrected data is passed to higher layers, such as [Teletext Row and Page Parsing](11_teletext_row_and_page_parsing_.md).
3. The user experiences seamless teletext functionality, even in noisy environments.

---

## Key Concepts

### 1. **Error Detection**
Error detection identifies whether errors exist in the received data. The abstraction leverages checksums, parity bits, and Hamming codes to validate data integrity.

### 2. **Error Correction**
Once an error is detected, the abstraction attempts to correct it:
- **Single-Bit Errors**: Can be corrected using Hamming codes.
- **Double-Bit Errors**: These are reported as uncorrectable since they exceed the error correction capability of Hamming codes.

### 3. **Error Reporting**
When errors cannot be corrected, the system generates error reports. This ensures that uncorrectable data is flagged for further handling, such as requesting retransmission or displaying a fallback message.

### 4. **Integration with Hamming Decoder**
The abstraction relies on [Hamming Decoder](14_hamming_decoder_.md) to perform the core error detection and correction at the bit level. The error correction layer acts as a higher-level integration point, coordinating these operations.

---

## How to Use Error Correction

### Step 1: Validate and Correct a Packet
To validate and correct a received teletext packet, use the `correctPacket` method. This combines error detection and correction.

#### Example Code:
```cpp
bool success = ErrorCorrection::correctPacket(packetData);
```

**Explanation**:
- `packetData`: Raw data from the teletext stream.
- `success`: Returns `true` if the packet was corrected successfully. If `false`, the packet is deemed uncorrectable.

---

### Step 2: Detect Errors in a Block
To check for errors in a block of data, use the `checkErrors` method. This checks for parity violations or Hamming code mismatches.

#### Example Code:
```cpp
bool hasErrors = ErrorCorrection::checkErrors(blockData);
```

**Explanation**:
- `blockData`: A block of teletext data to validate.
- `hasErrors`: Returns `true` if errors are detected, `false` otherwise.

---

### Step 3: Extract Corrected Data
If a packet is successfully corrected, use the `getCorrectedData` method to retrieve the clean data.

#### Example Code:
```cpp
auto correctedData = ErrorCorrection::getCorrectedData(packetData);
```

**Explanation**:
- `packetData`: The original packet with errors (if any).
- `correctedData`: Returns the corrected data as a usable output.

---

## Internal Implementation

### Step-by-Step Workflow

Below is a high-level overview of how the **Error Correction** abstraction processes teletext data:

```mermaid
sequenceDiagram
    participant User as User
    participant Receiver as Teletext Receiver
    participant ErrorCorrection as Error Correction
    participant Hamming as Hamming Decoder
    participant Parser as Page Parser
    
    User->>Receiver: Request Teletext Page
    Receiver->>ErrorCorrection: Receive Raw Packet
    ErrorCorrection->>Hamming: Validate and Correct Data
    Hamming-->>ErrorCorrection: Return Corrected or Flagged Data
    ErrorCorrection->>Parser: Provide Clean Data
    Parser-->>User: Display Teletext Page
```

**Explanation**:
1. The user requests a teletext page, and the receiver collects raw packets from the broadcast.
2. The packets are passed to the **Error Correction** abstraction for validation and correction.
3. The abstraction uses the **Hamming Decoder** to detect and fix errors in the data.
4. Corrected data is passed to the page parser for rendering, ensuring the user sees the intended content.

---

### Code References

#### 1. Correcting a Packet
File: `subttxrend-common/src/ErrorCorrection.cpp`

The `correctPacket` method validates and corrects a teletext packet.

#### Example Code:
```cpp
bool ErrorCorrection::correctPacket(std::vector<std::uint8_t>& packet) {
    for (auto& byte : packet) {
        auto corrected = Hamming::decode84(byte);
        if (corrected == -1) {
            return false; // Uncorrectable error
        }
        byte = corrected;
    }
    return true;
}
```

**Explanation**:
- Iterates through the packet and decodes each byte using Hamming(8,4).
- If any byte has an uncorrectable error, the method returns `false`.

---

#### 2. Checking for Errors
File: `subttxrend-common/src/ErrorCorrection.cpp`

The `checkErrors` method detects errors in a block of data.

#### Example Code:
```cpp
bool ErrorCorrection::checkErrors(const std::vector<std::uint8_t>& block) {
    for (const auto& byte : block) {
        if (Hamming::decode84(byte) == -1) {
            return true; // Error detected
        }
    }
    return false;
}
```

**Explanation**:
- Iterates through the block and checks each byte for errors using Hamming(8,4).
- Returns `true` if any byte contains an error.

---

#### 3. Retrieving Corrected Data
File: `subttxrend-common/src/ErrorCorrection.cpp`

The `getCorrectedData` method extracts clean data after correction.

#### Example Code:
```cpp
std::vector<std::uint8_t> ErrorCorrection::getCorrectedData(const std::vector<std::uint8_t>& packet) {
    std::vector<std::uint8_t> correctedData;
    for (const auto& byte : packet) {
        correctedData.push_back(Hamming::decode84(byte));
    }
    return correctedData;
}
```

**Explanation**:
- Decodes each byte in the packet and appends the corrected value to the output.
- Returns the corrected data as a new vector.

---

## Summary

In this chapter, we explored the **Error Correction** abstraction, which ensures the integrity of teletext data by detecting and correcting errors. We learned how to validate and correct packets, check for errors, and retrieve corrected data. This abstraction integrates seamlessly with the [Hamming Decoder](14_hamming_decoder_.md) to provide robust error handling.

In the next chapter, we will explore [Database and Caching](16_database_and_caching_.md), focusing on how teletext data is stored and accessed efficiently.

[Next Chapter: Database and Caching](16_database_and_caching_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)