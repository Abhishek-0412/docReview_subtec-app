# Chapter 16: Database and Caching

In the previous chapter, [Error Correction](15_error_correction_.md), we explored how errors in teletext data are detected and corrected to ensure reliable data transmission. Now, we turn our attention to **Database and Caching**, which provides efficient storage and retrieval mechanisms for teletext pages and subtitle data. This chapter will explain how these core abstractions work together to enhance performance and enable smooth user experiences.

---

## Introduction

The **Database and Caching** abstraction addresses the challenge of managing teletext pages and subtitle data in a high-performance environment. Teletext systems typically operate with a finite amount of memory while needing to process a large number of pages. Without an effective caching strategy, users might experience delays or inconsistent navigation when accessing teletext pages.

### Motivation

Imagine a situation where a user is browsing teletext content to check live sports updates. As they navigate between pages, the system must:
1. Quickly retrieve the requested page from memory.
2. Cache relevant pages (e.g., linked pages, subpages) for faster access.
3. Manage memory efficiently by discarding unused or outdated pages.

The **Database and Caching** abstraction solves this problem by combining a **database** to organize teletext pages and **caching mechanisms** to optimize memory usage and retrieval times.

---

## Key Concepts

### 1. **Database**
The database serves as the central storage for teletext pages. It organizes pages into **magazines** (groups of pages) and supports:
- **Page Metadata**: Stores information like page IDs and navigation links.
- **Subpage Management**: Tracks subpages (e.g., 1/2, 2/2) for each teletext page.

### 2. **Cache**
The cache is a fast-access storage layer that temporarily holds pages in memory. Key features include:
- **Page Caching**: Stores frequently accessed or linked pages for quick retrieval.
- **Clear Pages**: Allocates empty pages for new or incoming data.
- **Cache Range**: Dynamically manages a range of cached pages around the current page.

### 3. **Memory Efficiency**
The abstraction ensures efficient use of memory by:
- Freeing up unused pages.
- Limiting the number of pages stored in the cache.
- Handling memory allocation errors gracefully.

---

## How to Use Database and Caching

### Step 1: Set the Current Page
Use the `setCurrentPage` method to set the page currently being viewed.

#### Example Code:
```cpp
cache.setCurrentPage(PageId(100, 0));
```

**Explanation**:
- `PageId(100, 0)`: Represents page 100, subpage 0.
- This updates the cache to prioritize page 100 and its linked pages.

---

### Step 2: Retrieve a Cached Page
Use the `getPage` method to retrieve a cached page. If the page is not in the cache, the method returns `nullptr`.

#### Example Code:
```cpp
const PageDisplayable* page = cache.getPage(PageId(100, 1));
```

**Explanation**:
- `PageId(100, 1)`: Represents page 100, subpage 1.
- `page`: Points to the cached page if available, or `nullptr` if the page is not cached.

---

### Step 3: Insert a New Page into the Cache
To add a new page to the cache, use the `insertPage` method.

#### Example Code:
```cpp
cache.insertPage(newPage);
```

**Explanation**:
- `newPage`: A pointer to the page object being cached.
- The cache decides whether to keep or discard the page based on its relevance.

---

### Step 4: Clear the Cache
To clear all cached pages, use the `clear` method.

#### Example Code:
```cpp
cache.clear();
```

**Explanation**:
- This releases all cached pages and resets the cache state.

---

## Internal Implementation

### Step-by-Step Workflow

Here’s an overview of how the **Database and Caching** abstraction manages pages when a user requests a teletext page:

```mermaid
sequenceDiagram
    participant User as User
    participant Cache as Cache
    participant Database as Database
    participant Memory as Memory Manager
    
    User->>Cache: Request Page 100
    Cache->>Database: Check for Page 100
    Database-->>Cache: Page Metadata Found
    Cache->>Memory: Allocate Page in Cache
    Memory-->>Cache: Page Allocated
    Cache-->>User: Provide Cached Page
```

**Explanation**:
1. The user requests a teletext page.
2. The cache checks if the page is already cached.
3. If the page is not cached, the database retrieves its metadata.
4. The memory manager allocates space for the page in the cache.
5. The page is returned to the user.

---

### Code References

#### 1. Setting the Current Page
File: `ttxdecoder/src/CacheImpl.cpp`

The `setCurrentPage` method updates the current page and manages linked pages.

#### Example Code:
```cpp
void CacheImpl::setCurrentPage(PageId pageId) {
    if (pageId == m_currentPageId) return;
    m_currentPageId = pageId;
    refreshCachedPages();
}
```

**Explanation**:
- Checks if the page is already the current page.
- Updates the cache and refreshes cached pages.

---

#### 2. Retrieving a Page
File: `ttxdecoder/src/CacheImpl.cpp`

The `getPage` method retrieves a cached page.

#### Example Code:
```cpp
const PageDisplayable* CacheImpl::getPage(PageId pageId) {
    return getPageInternal(pageId);
}
```

**Explanation**:
- Delegates the retrieval to the internal `getPageInternal` method.

---

#### 3. Caching Linked Pages
File: `ttxdecoder/src/CacheImpl.cpp`

The `setLinkedPages` method caches pages linked to the current page.

#### Example Code:
```cpp
void CacheImpl::setLinkedPages(const PageId* pageIds, std::size_t count) {
    for (std::size_t i = 0; i < count; ++i) {
        if (pageIds[i].isValidDecimal()) {
            m_linkedPageIds[i] = pageIds[i];
        }
    }
    refreshCachedPages();
}
```

**Explanation**:
- Iterates through the provided page IDs.
- Caches valid linked pages.

---

#### 4. Clearing the Cache
File: `ttxdecoder/src/CacheImpl.cpp`

The `clear` method releases all cached pages.

#### Example Code:
```cpp
void CacheImpl::clear() {
    m_cachedPages.iterate([](CachePage* page) { delete page; });
}
```

**Explanation**:
- Iterates through all cached pages and deletes them.

---

## Summary

In this chapter, we explored the **Database and Caching** abstraction, which combines a database for organizing teletext pages with a cache for efficient retrieval and memory management. We learned how to set the current page, retrieve cached pages, insert new pages, and clear the cache. This abstraction ensures smooth teletext navigation and optimized memory usage.

In the next chapter, we will dive into [Logging](17_logging_.md), which focuses on tracking application behavior and debugging issues effectively.

[Next Chapter: Logging](17_logging_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)