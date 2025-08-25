# Chapter 11: Teletext Row and Page Parsing

In the previous chapter, [Subtitle Protocols](10_subtitle_protocols_.md), we explored how subtitle data is handled through various protocols, ensuring proper synchronization and parsing of formats like WebVTT and TTML. In this chapter, we turn our focus to **Teletext Row and Page Parsing**, an essential abstraction for processing teletext data at the row and page levels.

---

## Introduction

Teletext is a broadcast data format that carries text-based information, such as news, weather updates, or subtitles, within the television signal. This data is organized into pages and rows, making it possible for users to navigate through different screens of information.

### Motivation

Imagine a broadcasting system that provides teletext services. A user selects a specific teletext page (e.g., page 100 for news), and the system retrieves the corresponding data. The teletext engine must correctly parse this data, extract rows of text, handle metadata such as control information, and display the content in an organized manner.

The **Teletext Row and Page Parsing** abstraction in the `subtec-app` project solves this problem by providing tools to:
1. Parse teletext rows and pages.
2. Extract and process metadata, such as page control information.
3. Handle row-specific properties, including character encoding and color attributes.

This chapter will introduce you to the key concepts, explain how to use this abstraction, and dive into its internal implementation.

---

## Key Concepts

### 1. **Rows and Pages**
- A **teletext page** consists of multiple rows of text, with each row containing up to 40 characters.
- Pages may include a header row (row 0) that contains metadata, such as the page title or timestamp.
- Rows hold the actual text data and may include additional properties like colors or spacing attributes.

### 2. **Page Metadata**
Metadata includes information about a page, such as:
- **Page ID**: A unique identifier for the page.
- **Control Info**: Flags that indicate special properties (e.g., whether the page should be cleared before rendering).

### 3. **Character Properties**
Each character in a row can have additional properties, such as:
- **Foreground and Background Colors**: Define the colors of the text and its background.
- **Double Height or Width**: Specifies whether the character occupies more than one row or column.

---

## How to Use Teletext Row and Page Parsing

### Step 1: Parse a Teletext Page
To parse a teletext page, use the `parsePage` function, which takes the raw page data as input and decodes its rows.

#### Example Code:
```cpp
DecodedPage targetPage;
parser.parsePage(pageDisplayable, header, mode, navigationMode, targetPage);
```

**Explanation**:
- `pageDisplayable`: Represents the raw data of the teletext page.
- `header`: Contains metadata like the page ID and control info.
- `mode`: Specifies the parsing mode (e.g., full page or clock-only).
- `navigationMode`: Defines the navigation links to populate.
- `targetPage`: The output object where the parsed rows and metadata will be stored.

---

### Step 2: Retrieve and Modify a Specific Row
Once a page is parsed, you can access its rows and modify their content or properties.

#### Example Code:
```cpp
DecodedPageRow& row = targetPage.getRow(5);
row.setCharacter(10, 'A');
```

**Explanation**:
- `getRow(5)`: Retrieves the 6th row (index starts at 0).
- `setCharacter(10, 'A')`: Sets the 11th character in the row to 'A'.

---

### Step 3: Handle Metadata
You can access and modify the page's metadata, such as its ID or control information.

#### Example Code:
```cpp
targetPage.setPageId(PageId(100));
targetPage.setPageControlInfo(0x02);
```

**Explanation**:
- `setPageId(100)`: Sets the page ID to 100.
- `setPageControlInfo(0x02)`: Updates the control information for the page.

---

## Internal Implementation

### Step-by-Step Workflow: Parsing a Teletext Page

Here’s a high-level overview of what happens when a teletext page is parsed:

```mermaid
sequenceDiagram
    participant App as Application
    participant Parser as Teletext Parser
    participant Page as Decoded Page
    participant Row as Decoded Row
    
    App->>Parser: Parse Page (raw data)
    Parser->>Page: Initialize Page Metadata
    Parser->>Row: Parse Row Data (row-by-row)
    Row-->>Page: Add Parsed Rows
    Parser-->>App: Return Parsed Page
```

**Explanation**:
1. The application requests the parser to decode a teletext page.
2. The parser initializes the page’s metadata, such as its ID and control info.
3. The parser processes each row, decoding its characters and properties.
4. The decoded rows are added to the page, which is returned to the application.

---

### Code References

#### 1. Parsing a Page
File: `ttxdecoder/src/Parser.cpp`

The `parsePage` function handles the overall parsing of a teletext page.

#### Example Code:
```cpp
bool Parser::parsePage(const PageDisplayable& page,
                       const PacketHeader& header,
                       const Mode mode,
                       const NavigationMode navigationMode,
                       DecodedPage& target) {
    if (mode == Mode::FULL_PAGE) {
        target.clear();
    }
    processPageInfo(header, target);
    for (std::uint8_t i = 1; i <= 24; ++i) {
        processDisplayableRow(page.getLopData(i), target.getRow(i));
    }
    return true;
}
```

**Explanation**:
- `target.clear()`: Clears the page before parsing if in full-page mode.
- `processPageInfo`: Extracts metadata from the header.
- `processDisplayableRow`: Decodes each row of the page.

---

#### 2. Processing a Row
File: `ttxdecoder/src/Parser.cpp`

The `processDisplayableRow` function decodes a single row of a teletext page.

#### Example Code:
```cpp
RowParseResult Parser::processDisplayableRow(const PacketLopData& source,
                                             DecodedPageRow& target) {
    return parseRow(source.getBuffer(), source.getBufferLength(), target);
}
```

**Explanation**:
- `source.getBuffer()`: Retrieves the raw row data.
- `parseRow`: Decodes the characters and their properties.

---

#### 3. Parsing Row Characters
File: `ttxdecoder/src/Parser.cpp`

The `parseRowCharacter` function decodes individual characters in a row.

#### Example Code:
```cpp
RowParseResult Parser::parseRowCharacter(ParserRowContext& context,
                                         DecodedPageRow& decodedRow,
                                         uint8_t column,
                                         int8_t inputCharacter) {
    uint16_t character = static_cast<uint16_t>(inputCharacter);
    decodedRow.setCharacter(column, character);
    return RowParseResult();
}
```

**Explanation**:
- `inputCharacter`: The raw character to decode.
- `setCharacter`: Stores the decoded character in the row.

---

## Summary

In this chapter, we explored **Teletext Row and Page Parsing**, an abstraction for decoding teletext pages. We learned how teletext pages are parsed, rows are processed, and metadata is handled. This abstraction ensures that teletext data is decoded and presented accurately.

In the next chapter, we will delve into [Teletext Navigation](12_teletext_navigation_.md), where we will explore how users can browse through teletext pages and interact with navigation links.

[Next Chapter: Teletext Navigation](12_teletext_navigation_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)