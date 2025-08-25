# Chapter 12: Teletext Navigation

In the previous chapter, [Teletext Row and Page Parsing](11_teletext_row_and_page_parsing_.md), we explored how teletext data is parsed into rows and pages, making it possible to render organized content. In this chapter, we will focus on **Teletext Navigation**, which builds on top of parsed teletext pages to allow users to navigate between them. This includes handling links and implementing FLOF (Full Level One Features) navigation.

---

## Introduction

Teletext Navigation provides the logic to move between teletext pages seamlessly. This includes navigating to the next or previous page, jumping to specific linked pages, and handling FLOF navigation, which uses color-coded keys (red, green, yellow, cyan) to quickly access relevant information.

### Motivation

Consider a user browsing teletext on a TV. They want to:
1. Move to the next or previous page using standard navigation commands.
2. Use the red, green, yellow, or cyan keys to jump to pages linked via the FLOF system (e.g., a sports page or a weather page).
3. Navigate to subpages or linked sections within the current magazine.

The **Teletext Navigation** abstraction solves this by providing a robust system to manage page transitions, handle navigation states, and interpret FLOF links. It ensures that the user’s navigation actions are processed accurately and efficiently.

---

## Key Concepts

### 1. **Page Navigation**
- **Next Page**: Moves to the next valid teletext page.
- **Previous Page**: Moves to the previous valid teletext page.
- **Subpage Navigation**: Allows movement between subpages of a teletext page.

### 2. **FLOF (Full Level One Features) Navigation**
FLOF links are a set of quick-access keys (red, green, yellow, cyan) that point to specific pages. These links are defined within a teletext page and provide an intuitive way for users to jump between related sections.

### 3. **Navigation Modes**
The navigation logic can operate in different modes, such as:
- **Default Mode**: Standard navigation using next/previous page logic.
- **FLOF Mode**: Navigation using color-coded FLOF links.

### 4. **Navigation State**
The state of navigation determines the availability of links (e.g., whether FLOF links are defined for the current page).

---

## How to Use Teletext Navigation

### Step 1: Navigate to the Next or Previous Page
Use `getNextPageId` or `getPrevPageId` to retrieve the ID of the next or previous page.

#### Example Code:
```cpp
PageId nextPage = engine.getNextPageId(currentPageId);
PageId prevPage = engine.getPrevPageId(currentPageId);
```

**Explanation**:
- `getNextPageId`: Returns the ID of the next valid page based on the navigation mode.
- `getPrevPageId`: Returns the ID of the previous valid page.
- `currentPageId`: Represents the ID of the current page.

---

### Step 2: Navigate Using FLOF Links
Retrieve the page ID associated with a specific FLOF key (e.g., red, green, yellow, cyan).

#### Example Code:
```cpp
PageId greenLink = engine.getPageId(PageIdType::GREEN_KEY);
```

**Explanation**:
- `getPageId`: Retrieves the page ID linked to the specified FLOF key.
- `PageIdType::GREEN_KEY`: Represents the green FLOF key.

---

### Step 3: Check Navigation State
Determine the current navigation state (e.g., FLOF, TOP, or DEFAULT).

#### Example Code:
```cpp
NavigationState state = engine.getNavigationState();
```

**Explanation**:
- `getNavigationState`: Returns the navigation state based on the links available on the current page.

---

## Internal Implementation

### Step-by-Step Workflow: Teletext Navigation

Here’s an overview of how Teletext Navigation handles a user’s request to navigate between pages:

```mermaid
sequenceDiagram
    participant User as User
    participant Engine as Navigation Engine
    participant Database as Page Database
    
    User->>Engine: Request Next Page
    Engine->>Database: Retrieve Next Page ID
    Database-->>Engine: Provide Page ID
    Engine-->>User: Display Next Page
    
    User->>Engine: Press Green (FLOF)
    Engine->>Database: Lookup Green Link
    Database-->>Engine: Provide Linked Page ID
    Engine-->>User: Display Linked Page
```

**Explanation**:
1. The user requests navigation (e.g., next page or a FLOF link).
2. The engine queries the database for the associated page ID.
3. The result is returned, and the page is displayed.

---

### Code References

#### 1. Retrieving Next or Previous Page
File: `ttxdecoder/src/EngineImpl.cpp`

The `getNextPageId` and `getPrevPageId` methods retrieve the IDs of adjacent pages.

#### Example Code:
```cpp
PageId EngineImpl::getNextPageId(const PageId& inputPageId) const {
    return m_database->getNextPage(inputPageId, m_navigationMode);
}

PageId EngineImpl::getPrevPageId(const PageId& inputPageId) const {
    return m_database->getPrevPage(inputPageId, m_navigationMode);
}
```

**Explanation**:
- `m_database->getNextPage`: Queries the database for the next page ID.
- `m_navigationMode`: Determines how navigation is handled.

---

#### 2. Handling FLOF Links
File: `ttxdecoder/src/EngineImpl.cpp`

The `getPageId` method retrieves the page ID linked to a specific FLOF key.

#### Example Code:
```cpp
PageId EngineImpl::getPageId(PageIdType type) const {
    if (type == PageIdType::GREEN_KEY) {
        return m_pageData.getColourKeyLink(DecodedPage::Link::GREEN);
    }
    return PageId();
}
```

**Explanation**:
- `DecodedPage::Link::GREEN`: Represents the green FLOF key.
- `m_pageData.getColourKeyLink`: Retrieves the linked page ID.

---

#### 3. Determining Navigation State
File: `ttxdecoder/src/EngineImpl.cpp`

The `getNavigationState` method determines the current navigation state.

#### Example Code:
```cpp
NavigationState EngineImpl::getNavigationState() const {
    if (m_pageData.getColourKeyLink(DecodedPage::Link::FLOF_INDEX).isValidDecimal()) {
        return NavigationState::FLOF;
    }
    return NavigationState::DEFAULT;
}
```

**Explanation**:
- Checks if FLOF links are valid for the current page.
- Returns `NavigationState::FLOF` if links are available, or `NavigationState::DEFAULT` otherwise.

---

## Summary

In this chapter, we explored **Teletext Navigation**, which enables movement between teletext pages and the use of FLOF links for quick access to related content. We covered how to navigate to the next or previous page, use FLOF keys, and determine navigation states. This abstraction ensures that users can browse teletext efficiently and intuitively.

In the next chapter, we will delve into [Teletext Charset Handling](13_teletext_charset_handling_.md), which focuses on managing character sets for teletext data.

[Next Chapter: Teletext Charset Handling](13_teletext_charset_handling_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)