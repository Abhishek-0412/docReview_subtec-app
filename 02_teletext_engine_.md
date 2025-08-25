# Chapter 2: Teletext Engine

In [Chapter 1: Subtitle Renderer](01_subtitle_renderer_.md), we explored how subtitle data is rendered across various formats. In this chapter, we will focus on the **Teletext Engine**, a critical component for processing teletext data, managing pages, and decoding packets. 

---

## Introduction

Teletext is a broadcast data format that embeds text information within the video signal. It is widely used for subtitles, news updates, or additional information services in television systems. The **Teletext Engine** in the `subtec-app` project provides the foundational abstraction to handle this data, ensuring efficient processing, page navigation, and packet decoding.

The **Teletext Engine** solves the problem of interpreting raw teletext data transmitted by a broadcaster and transforming it into meaningful pages and subpages that users can interact with. For example, in a television broadcast, users may want to navigate through teletext pages (e.g., from a news page to a sports page). The **Teletext Engine** processes the incoming data and allows this navigation seamlessly.

---

## Key Responsibilities of the Teletext Engine

The **Teletext Engine** performs three main tasks:

1. **Teletext Data Decoding**: It processes raw teletext packets and extracts meaningful information such as page content, metadata, and navigation links.
2. **Page Management**: It organizes teletext pages and subpages, enabling efficient retrieval and navigation.
3. **Error Handling**: It ensures robustness by addressing errors in the transmitted data, such as corrupted packets.

---

## Understanding the Teletext Engine Workflow

To understand how the Teletext Engine works, let’s break it down into smaller components.

### 1. **Initialization**

The Teletext Engine is initialized with necessary dependencies, such as a database for storing pages and a cache for quick access.

#### Example Code:
```cpp
std::unique_ptr<Engine> EngineFactory::createEngine(EngineClient& client,
                                                    std::unique_ptr<Allocator> allocator) {
    return std::unique_ptr<Engine>(new EngineImpl(client, std::move(allocator)));
}
```

**Explanation**:  
- `EngineClient`: Represents the client interacting with the Teletext Engine.  
- `Allocator`: A memory allocator that ensures efficient use of resources.  
This step sets up the environment for the Teletext Engine to start processing data.

---

### 2. **Processing Teletext Packets**

The engine processes teletext packets received from the broadcaster. These packets contain encoded teletext data, which is decoded to extract pages and metadata.

#### Example Code:
```cpp
bool EngineImpl::addPesPacket(const std::uint8_t* packet, std::uint16_t length) {
    return m_pesBuffer->addPesPacket(packet, length);
}
```

**Explanation**:  
- `packet`: The raw teletext packet data.  
- `length`: The size of the packet in bytes.  
The packet is added to the internal buffer for further processing.

---

### 3. **Page Management**

The engine manages teletext pages, ensuring efficient navigation between pages and subpages. For example, users can move to the next or previous page.

#### Example Code:
```cpp
PageId EngineImpl::getNextPageId(const PageId& inputPageId) const {
    return m_database->getNextPage(inputPageId, m_navigationMode);
}
```

**Explanation**:  
- `inputPageId`: The current page ID.  
The function retrieves the ID of the next page based on the navigation mode.

---

### 4. **Rendering Teletext Pages**

Once a page is decoded, it is made available for rendering. The engine also provides additional metadata, such as links to related pages.

#### Example Code:
```cpp
void EngineImpl::refreshPageData(const PageDisplayable& page, 
                                 const PacketHeader& header, 
                                 const Parser::Mode mode) {
    m_parser->parsePage(page, header, mode, m_navigationMode, m_pageData);
}
```

**Explanation**:  
- `page`: The decoded teletext page.  
- `header`: Metadata for the page.  
- `mode`: Specifies the parsing level (e.g., full page or clock-only mode).  
This function updates the page data for the client.

---

## Internal Implementation

To understand what happens under the hood, let’s walk through the internal steps of the Teletext Engine.

### Step-by-Step Workflow

Below is a simplified sequence diagram showing how the Teletext Engine processes and renders a page:

```mermaid
sequenceDiagram
    participant Client as Client
    participant Engine as Teletext Engine
    participant Decoder as Packet Decoder
    participant DB as Database
    participant Cache as Cache

    Client->>Engine: Add Teletext Packet
    Engine->>Decoder: Process Packet Data
    Decoder->>DB: Update Page Data
    Decoder->>Cache: Store Decoded Page
    Client->>Engine: Request Page
    Engine->>Cache: Retrieve Page
    Engine->>Client: Return Page Data
```

---

### Code References

The implementation of the Teletext Engine is distributed across multiple files. Here’s a brief walkthrough:

1. **Packet Processing**  
   File: `ttxdecoder/src/Decoder.cpp`  
   The `Decoder` class handles the decoding of teletext packets and updates the database with page data.

   #### Example Code:
   ```cpp
   void Decoder::processPacketData(PesPacketReader& reader) {
       m_collector.processPacketData(reader);
   }
   ```

   **Explanation**:  
   - `reader`: Reads the raw packet data.  
   This function forwards the packet data to a collector for detailed processing.

2. **Page Management**  
   File: `ttxdecoder/src/Database.cpp`  
   The `Database` class manages teletext pages and supports navigation.

   #### Example Code:
   ```cpp
   PageId Database::getNextPage(const PageId& inputPage, 
                                NavigationMode navigationMode) const {
       return calculateNextPage(inputPage);
   }
   ```

   **Explanation**:  
   - `inputPage`: The current page.  
   - `navigationMode`: Determines the navigation logic.  
   This function calculates the next page based on the current page ID.

3. **Rendering and Parsing**  
   File: `ttxdecoder/src/EngineImpl.cpp`  
   The `EngineImpl` class manages the overall workflow, including rendering and parsing.

   #### Example Code:
   ```cpp
   void EngineImpl::refreshPageData(const PageDisplayable& page, 
                                    const PacketHeader& header, 
                                    const Parser::Mode mode) {
       m_parser->parsePage(page, header, mode, m_navigationMode, m_pageData);
   }
   ```

   **Explanation**:  
   This function updates the page data and prepares it for rendering.

---

## Summary

In this chapter, we explored the **Teletext Engine**, its responsibilities, and its internal workflow. The engine processes raw teletext data, manages pages, and enables navigation. By understanding these concepts, you can effectively work with teletext data in the `subtec-app` project.

In the next chapter, we will dive into [WebVTT Parsing and Rendering](03_webvtt_parsing_and_rendering_.md), another key component for handling subtitle data in modern applications.

[Next Chapter: WebVTT Parsing and Rendering](03_webvtt_parsing_and_rendering_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)