# Chapter 8: Configuration Management

In the previous chapter, [Window and Region Management](07_window_and_region_management_.md), we explored how windows and regions are used to define the areas where subtitles and teletext content are rendered. Now, we turn our attention to **Configuration Management**, a critical abstraction for managing settings and preferences related to subtitle and teletext rendering.

---

## Introduction

Configuration Management provides a centralized system for managing the various settings that control how subtitles and teletext are rendered. These settings include default values, custom options, and dynamic updates based on user preferences or application requirements. 

### Motivation

Imagine a streaming application that supports multiple subtitle formats like WebVTT, DVBSub, and Closed Captions. Each format may require specific configurations, such as font sizes, background transparency, or grid dimensions. Additionally, users might want to adjust these settings—for example, increasing the font size for better readability or changing the subtitle color for better visibility.

The **Configuration Management** abstraction in `subtec-app` solves this problem by offering:
1. **Default Settings**: Predefined values for common configuration options.
2. **Customizable Options**: Flexibility to override defaults with user-specific preferences.
3. **Dynamic Access**: The ability to retrieve and utilize configurations during runtime.

By centralizing these configurations, the abstraction ensures consistency and flexibility across all subtitle and teletext rendering components.

---

## Key Concepts

### 1. **Configuration Entries**
Each configuration entry represents a key-value pair, where:
- **Key**: A unique identifier for the setting (e.g., `RDKENV.GFX.VL.APP.1.WIDTH` for the window width).
- **Value**: The corresponding value for the setting (e.g., `1280` for the width in pixels).

Some entries have default values that are used when no custom value is provided.

---

### 2. **Default Configuration**
The abstraction defines a set of default configuration entries (e.g., default font, grid size, and background transparency) to ensure the system works out-of-the-box without requiring user input.

Example Default Entries:
- `RDKENV.FEATURE.TTX.FONT.G0.NAME`: `"Bitstream Vera Sans Mono Bold"`
- `RDKENV.FEATURE.TTX.BG_ALPHA`: `255` (fully opaque background)

---

### 3. **Custom Configuration**
Users or applications can override default settings by providing custom values. These values are stored in a configuration file or dynamically set during runtime.

---

### 4. **Configuration Providers**
A **Configuration Provider** is a mechanism that allows components to retrieve configuration values. It abstracts the underlying storage (e.g., file-based or in-memory storage) and offers methods to:
- Check if a value exists for a given key.
- Retrieve values as strings, integers, arrays, or character pointers.

---

## How to Use Configuration Management

### Step 1: Retrieve a Configuration Value
To retrieve a configuration value, use the `get` method. If the key does not exist, a default value is returned.

#### Example Code:
```cpp
std::string fontName = configProvider.get("RDKENV.FEATURE.TTX.FONT.G0.NAME", "DefaultFont");
```

**Explanation**:
- `RDKENV.FEATURE.TTX.FONT.G0.NAME`: The key for the font setting.
- `"DefaultFont"`: The fallback value if the key does not exist.
- `fontName`: Stores the retrieved value, such as `"Bitstream Vera Sans Mono Bold"`.

---

### Step 2: Retrieve an Integer Value
For numeric settings, use `getInt` to retrieve the value as an integer.

#### Example Code:
```cpp
int width = configProvider.getInt("RDKENV.GFX.VL.APP.1.WIDTH", 1280);
```

**Explanation**:
- The key specifies the width of a graphical window.
- `1280` is the default value returned if the key does not exist.
- `width` will store the retrieved integer value.

---

### Step 3: Retrieve an Array of Values
To retrieve a list of values, use `getArray` with a specified separator.

#### Example Code:
```cpp
std::vector<std::string> logLevels = configProvider.getArray("LOGGER.LEVELS_DEFAULT", " ");
```

**Explanation**:
- The key specifies the default logging levels.
- `" "` is the separator used to split the string into individual values.
- `logLevels` will store an array of values such as `["FATAL", "ERROR", "WARNING", "INFO", "DEBUG", "TRACE"]`.

---

### Step 4: Add Custom Configuration Values
To override a default value, use the `addValue` method.

#### Example Code:
```cpp
configStorage.addValue("RDKENV.FEATURE.TTX.BG_ALPHA", "200");
```

**Explanation**:
- The key specifies the background transparency for teletext.
- `"200"` sets the transparency to a semi-transparent state.

---

## Internal Implementation

### Workflow: Retrieving a Configuration Value

Below is a high-level overview of how the Configuration Management abstraction retrieves a value for a given key:

```mermaid
sequenceDiagram
    participant App as Application
    participant Config as ConfigProvider
    participant Storage as ConfigProviderStorage
    
    App->>Config: Request Configuration Value (Key)
    Config->>Storage: Search for Key
    Storage-->>Config: Return Value or Default
    Config-->>App: Provide Result
```

**Explanation**:
1. The application requests a configuration value from the `ConfigProvider`.
2. The provider searches for the value in the underlying storage.
3. If the key is found, the value is returned. Otherwise, the default value is used.

---

### Code References

#### 1. Retrieving a Value
File: `subttxrend-common/src/ConfigProvider.cpp`

The `get` method retrieves a value as a string.

#### Example Code:
```cpp
std::string ConfigProvider::get(const std::string& key, const std::string& defaultValue) const {
    const char* value = getValue(key);
    return value ? value : defaultValue;
}
```

**Explanation**:
- `getValue(key)`: Searches for the key in the storage.
- If the key exists, its value is returned. Otherwise, the `defaultValue` is returned.

---

#### 2. Adding a Custom Value
File: `subttxrend-common/src/ConfigProviderStorage.cpp`

The `addValue` method adds a custom key-value pair to the storage.

#### Example Code:
```cpp
void ConfigProviderStorage::addValue(const std::string& key, const std::string& value) {
    m_values.insert(std::make_pair(key, value.c_str()));
}
```

**Explanation**:
- The key-value pair is added to the internal storage map (`m_values`).

---

#### 3. Retrieving Default Values
File: `subttxrend-ctrl/src/Configuration.cpp`

The `getValue` method checks if a key exists. If not, it returns the default value.

#### Example Code:
```cpp
const char* Configuration::getValue(const std::string& key) const {
    for (const auto& entry : DEFAULT_ENTRIES) {
        if (entry.m_key == key) {
            return m_configFile.getCstr(key, entry.m_defaultValue);
        }
    }
    return nullptr;
}
```

**Explanation**:
- The method iterates through the default entries to find a match.
- If the key exists, its value is returned.

---

## Summary

In this chapter, we explored **Configuration Management**, which provides a centralized system for managing subtitle and teletext settings. We learned how to retrieve default settings, override them with custom values, and dynamically access configurations during runtime. By understanding this abstraction, you can ensure consistent and flexible configurations across the `subtec-app` project.

In the next chapter, we will explore [Presentation Configurations](09_presentation_configurations_.md), which builds on this foundation to handle more advanced settings for subtitle and teletext presentation.

[Next Chapter: Presentation Configurations](09_presentation_configurations_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)