# Chapter 14: Hamming Decoder

In the previous chapter, [Teletext Charset Handling](13_teletext_charset_handling_.md), we explored how teletext character sets are managed to accurately render text in various languages and with special symbols. In this chapter, we will focus on the **Hamming Decoder**, a critical component designed for error detection and correction in teletext data transmission.

---

## Introduction

The **Hamming Decoder** abstraction is responsible for decoding and correcting errors in teletext data. Teletext data is transmitted over broadcast systems, where it can be affected by noise, leading to errors in the received data. This is where the Hamming Decoder comes in—it ensures that the data is reliable by detecting and correcting errors using **Hamming codes**.

### Motivation

Consider a teletext system where data is transmitted from a broadcaster to a user's television. During transmission, some bits of the data may become corrupted due to electrical interference or other issues. For example:
- A transmitted byte `10110010` might be received as `10110000`.
- Without error correction, the teletext page may display incorrect or unreadable content.

The **Hamming Decoder** solves this problem by detecting and correcting these errors to ensure that the transmitted data matches the original data. It uses algorithms based on **Hamming(24,18)** and **Hamming(8,4)** codes, which are widely used for error correction in digital communication systems.

---

## Key Concepts

### 1. **Hamming Codes**
Hamming codes are a type of error-correcting code. They add redundant bits (parity bits) to the data so that errors can be detected and corrected. For teletext, the following codes are used:
- **Hamming(24,18)**: Encodes 18 data bits into 24 bits by adding 6 parity bits. It can detect and correct single-bit errors.
- **Hamming(8,4)**: Encodes 4 data bits into 8 bits by adding 4 parity bits. It can also detect and correct single-bit errors.

### 2. **Error Detection and Correction**
The Hamming Decoder checks the received data for errors using a **syndrome value**, which indicates whether a bit is incorrect and where the error is located. If an error is found:
- **Single-bit errors**: The decoder corrects the error by flipping the identified bit.
- **Double-bit errors**: These cannot be corrected, and the decoder reports an error.

### 3. **Parity Bits**
Parity bits are calculated from the data bits during encoding and are used for error detection during decoding. For example:
- A parity bit may ensure that the number of `1`s in a specific group of bits is even or odd.

---

## How to Use the Hamming Decoder

### Step 1: Decode Hamming(24,18)
To decode 24-bit data and correct errors, use the `decode2418` method.

#### Example Code:
```cpp
std::int32_t result = Hamming::decode2418(byte1, byte2, byte3);
```

**Explanation**:
- `byte1`, `byte2`, `byte3`: Three bytes (24 bits) of received data.
- `result`: Returns the corrected 18-bit data if successful, or an error code if the data has uncorrectable errors.

---

### Step 2: Decode Hamming(8,4)
To decode 8-bit data and correct errors, use the `decode84` method.

#### Example Code:
```cpp
std::int8_t result = Hamming::decode84(receivedByte);
```

**Explanation**:
- `receivedByte`: The 8-bit received data.
- `result`: Returns the corrected 4-bit data if successful, or `-1` if the data has uncorrectable errors.

---

### Step 3: Decode with Parity Check
To decode an 8-bit byte with a parity check, use the `decodeParity` method.

#### Example Code:
```cpp
std::int8_t result = Hamming::decodeParity(receivedByte);
```

**Explanation**:
- `receivedByte`: The 8-bit received data.
- `result`: Returns the corrected 7-bit data without the parity bit if successful, or `-1` if the parity check fails.

---

## Internal Implementation

### Step-by-Step Workflow

Here’s a simplified overview of how the Hamming Decoder processes input data:

```mermaid
sequenceDiagram
    participant App as Application
    participant Decoder as Hamming Decoder
    participant LUT as Lookup Tables
    
    App->>Decoder: Decode Data (e.g., 24-bit input)
    Decoder->>LUT: Check Parity and Syndromes
    LUT-->>Decoder: Return Error Location
    Decoder-->>App: Corrected Data or Error
```

**Explanation**:
1. The application provides the received data to the decoder.
2. The decoder checks the parity bits and calculates the syndrome value using lookup tables.
3. If an error is detected, the decoder corrects the data or reports an uncorrectable error.
4. The corrected data is returned to the application.

---

### Code References

#### 1. Decoding Hamming(24,18)
File: `ttxdecoder/src/Hamming.cpp`

The `decode2418` method processes 24-bit data and corrects errors.

#### Example Code:
```cpp
std::int32_t Hamming::decode2418(std::uint8_t byte1,
                                 std::uint8_t byte2,
                                 std::uint8_t byte3) {
    std::uint8_t p[3] = {doByteFlip(byte1), doByteFlip(byte2), doByteFlip(byte3)};
    int e = hamm24par[0][p[0]] ^ hamm24par[1][p[1]] ^ hamm24par[2][p[2]];
    int x = hamm24val[p[0]] + (p[1] & 127) * 16 + (p[2] & 127) * 2048;
    return (x ^ hamm24cor[e]) | hamm24err[e];
}
```

**Explanation**:
- `doByteFlip(byteN)`: Reverses the bit order of the byte for processing.
- `hamm24par`: Lookup table for parity calculations.
- `hamm24val`: Extracts data bits from the input.
- `hamm24cor` and `hamm24err`: Correct errors or report uncorrectable errors.

---

#### 2. Decoding Hamming(8,4)
File: `ttxdecoder/src/Hamming.cpp`

The `decode84` method processes 8-bit data and corrects errors.

#### Example Code:
```cpp
std::int8_t Hamming::decode84(std::uint8_t byte) {
    return hamming84LookupTable[byte & 0xFF];
}
```

**Explanation**:
- `hamming84LookupTable`: A precomputed table for correcting 8-bit data.
- The method returns the corrected 4-bit data or an error code.

---

#### 3. Parity Check
File: `ttxdecoder/src/Hamming.cpp`

The `decodeParity` method validates the parity of an 8-bit byte.

#### Example Code:
```cpp
bool parityCheck(std::uint8_t byte) {
    std::uint8_t temp = bit<1>(byte) ^ bit<2>(byte) ^ bit<3>(byte) ^ bit<4>(byte);
    return temp == 1;
}
```

**Explanation**:
- `bit<N>(byte)`: Extracts the Nth bit of the byte.
- The method checks if the parity bit matches the calculated value.

---

## Summary

In this chapter, we explored the **Hamming Decoder**, which ensures the reliability of teletext data by detecting and correcting errors. We covered key concepts such as Hamming(24,18) and Hamming(8,4) codes, parity checks, and error correction. We also learned how to decode data using the `decode2418`, `decode84`, and `decodeParity` methods.

In the next chapter, we will dive into [Error Correction](15_error_correction_.md), which will expand on how errors in teletext data are managed across the system.

[Next Chapter: Error Correction](15_error_correction_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)