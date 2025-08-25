# Chapter 13: Teletext Charset Handling

In the previous chapter, [Teletext Navigation](12_teletext_navigation_.md), we explored how users can seamlessly navigate between teletext pages, including utilizing FLOF links for quick access. This chapter focuses on the **Teletext Charset Handling** abstraction, which is responsible for managing character mapping across various teletext national and special character sets.

---

## Introduction

Teletext is a widely used format for transmitting text-based information over broadcast systems. However, teletext data often uses a variety of character sets to represent text in different languages, including special symbols and diacritic marks. For example:
- A French teletext page may include characters like `é`, `ê`, or `ç`.
- A Greek page may use characters from the Greek alphabet, such as `α`, `β`, or `Ω`.
- Some pages may require special symbols like `£` or block mosaic characters for graphical rendering.

The **Teletext Charset Handling** abstraction solves the problem of interpreting these diverse character sets. It ensures that the correct mappings are applied so that teletext data is rendered accurately, regardless of language or special symbols. This ensures users see the correct text, symbols, and formatting on their screens.

### Key Use Case

Consider a teletext system that needs to render content in multiple languages. For example:
1. A user views a teletext page in German. The system must correctly display umlaut characters such as `ä`, `ö`, and `ü`.
2. The user switches to a page in Czech, which includes the caron diacritic (e.g., `š`, `č`, `ř`).
3. The system must handle these transitions seamlessly, applying the appropriate character set mappings for each language.

---

## Key Concepts

### 1. **Character Sets**
Teletext supports multiple character sets, including:
- **G0 Character Sets**: These are primary character sets, such as Latin, Cyrillic, Greek, Arabic, and Hebrew.
- **G2 Character Sets**: These include additional symbols and graphical characters, such as `£`, `¼`, and block mosaics.

### 2. **National Subsets**
Within a character set, there are **national subsets** tailored for specific languages. For example:
- The Latin G0 set has subsets for English, French, German, Polish, and others.
- Each subset maps specific characters (e.g., `#` for `£` in the UK subset).

### 3. **Diacritic Handling**
Diacritics are marks added to letters to indicate different pronunciations or meanings (e.g., `é`, `ü`, `ĉ`). The abstraction maps diacritic properties to the correct Unicode representation for each character.

### 4. **Charset Switching**
Some teletext pages use multiple character sets. The abstraction allows switching between primary and secondary character sets dynamically based on the content.

---

## How to Use Teletext Charset Handling

### Step 1: Initialize the Charset Handler
The first step is to initialize the `CharsetHandler` with the teletext engine. This loads all the supported character mappings.

#### Example Code:
```cpp
CharsetHandler charsetHandler;
charsetHandler.init(engine);
```

**Explanation**:
- `CharsetHandler`: Manages character set mappings.
- `init(engine)`: Loads mappings for all supported character sets using the teletext engine.

---

### Step 2: Map a Character
To map a teletext character to its Unicode equivalent, use the `mapG0Character` or `mapG1Character` methods.

#### Example Code:
```cpp
auto mappedChar = charsetMapping.mapG0Character(0x0041); // 'A'
```

**Explanation**:
- `mapG0Character(0x0041)`: Maps the character `0x0041` (ASCII `A`) to its Unicode equivalent.
- `mappedChar`: The Unicode character and any associated properties (e.g., diacritics).

---

### Step 3: Handle Diacritics
To apply a diacritic to a character, use the `getDiacriticCharacterCode` method.

#### Example Code:
```cpp
auto diacriticChar = CharsetHandler::getDiacriticCharacterCode(0x0041, Property::VALUE_DIACRITIC_GRAVE);
```

**Explanation**:
- `0x0041`: The base character (e.g., `A`).
- `Property::VALUE_DIACRITIC_GRAVE`: The diacritic to apply (grave accent).
- `diacriticChar`: The Unicode character representing `À`.

---

## Internal Implementation

### Step-by-Step Workflow

Here’s a simplified overview of how the `CharsetHandler` processes character mappings:

```mermaid
sequenceDiagram
    participant App as Application
    participant Handler as CharsetHandler
    participant Mapping as CharsetMapping
    participant Engine as Teletext Engine
    
    App->>Handler: Initialize CharsetHandler
    Handler->>Engine: Load Charset Mappings
    Engine-->>Handler: Provide Mappings
    
    App->>Handler: Map Character
    Handler->>Mapping: Retrieve Charset Mapping
    Mapping-->>Handler: Return Mapped Character
    Handler-->>App: Provide Mapped Character
```

**Explanation**:
1. The application initializes the `CharsetHandler` and loads character mappings from the teletext engine.
2. When a character is mapped, the handler retrieves the appropriate mapping from the `CharsetMapping` object.
3. The mapped character is returned to the application.

---

### Code References

#### 1. Initializing the Charset Handler
File: `subttxrend-ttxt/src/CharsetHandler.cpp`

The `init` method loads all character mappings for supported character sets.

#### Example Code:
```cpp
void CharsetHandler::init(const ttxdecoder::Engine& engine) {
    std::set<std::uint16_t> mappedChars;
    addMappedChars(mappedChars, engine, ttxdecoder::Charset::G0_LATIN);
    addMappedChars(mappedChars, engine, ttxdecoder::Charset::G0_CYRILLIC1);
    // Additional character sets...
}
```

**Explanation**:
- `addMappedChars`: Adds mappings for each character set (e.g., Latin, Cyrillic).
- `engine`: Provides the character mappings.

---

#### 2. Mapping a G0 Character
File: `ttxdecoder/src/CharsetMapping.cpp`

The `mapG0Character` method retrieves the mapping for a G0 character.

#### Example Code:
```cpp
CharPropertyPair CharsetMapping::mapG0Character(const std::uint16_t character) const {
    return mapCharacter(character, m_charsetMaps[m_currentG0]);
}
```

**Explanation**:
- `character`: The input character code.
- `mapCharacter`: Retrieves the mapped character from the current G0 character set.

---

#### 3. Handling Diacritics
File: `subttxrend-ttxt/src/CharsetHandler.cpp`

The `getDiacriticCharacterCode` method applies a diacritic to a base character.

#### Example Code:
```cpp
std::uint16_t CharsetHandler::getDiacriticCharacterCode(std::uint16_t character,
                                                        std::uint16_t diacriticProperty) {
    if (character == 0x0041 && diacriticProperty == Property::VALUE_DIACRITIC_GRAVE) {
        return 0x00C0; // 'À'
    }
    return character;
}
```

**Explanation**:
- `character`: The base character.
- `diacriticProperty`: The diacritic to apply (e.g., grave, acute).
- Returns the mapped character (e.g., `À` for base `A` with grave accent).

---

## Summary

In this chapter, we explored **Teletext Charset Handling**, which manages character mapping for teletext national and special character sets. We learned how to initialize the `CharsetHandler`, map characters, and handle diacritics. This abstraction ensures accurate rendering of teletext content across multiple languages and character sets.

In the next chapter, we will dive into [Hamming Decoder](14_hamming_decoder_.md), which focuses on error detection and correction in teletext data transmission.

[Next Chapter: Hamming Decoder](14_hamming_decoder_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)