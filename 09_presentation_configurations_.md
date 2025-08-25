# Chapter 9: Presentation Configurations

In the previous chapter, [Configuration Management](08_configuration_management_.md), we explored how subtitle and teletext settings are centrally managed, allowing for dynamic and consistent configurations across the system. Building on that, this chapter introduces **Presentation Configurations**, which handle presentation-level settings specifically for subtitle and teletext rendering.

---

## Introduction

The **Presentation Configurations** abstraction manages high-level rendering settings that control how subtitles and teletext are visually presented on the screen. While [Configuration Management](08_configuration_management_.md) handles general settings, **Presentation Configurations** focus on advanced visual aspects, ensuring subtitles and teletext are displayed optimally for the end user.

### Motivation

Imagine a streaming application that supports both subtitles and teletext for accessibility and user convenience. The application needs to manage settings such as:
1. **Font Size**: Adjusting subtitle size for readability based on screen resolution.
2. **Transparency**: Configuring background transparency so subtitles do not obscure video content.
3. **Rendering Timing**: Ensuring subtitles appear and disappear at the correct times.

The **Presentation Configurations** abstraction solves this by providing tools to define and manage these settings at the presentation level, ensuring consistent and visually optimized rendering.

---

## Key Concepts

### 1. **Presentation-Level Customization**
Presentation Configurations allow dynamic adjustments to how subtitles and teletext are visually rendered. This includes:
- **Font Settings**: Selecting font type and size.
- **Transparency Levels**: Configuring background and text transparency.
- **Timing Adjustments**: Synchronizing rendering with playback.

### 2. **Default and Customized Settings**
Similar to [Configuration Management](08_configuration_management_.md), Presentation Configurations use default values but allow custom overrides based on user preferences or application requirements.

### 3. **Validation and Limits**
To ensure stability, the abstraction validates settings (e.g., ensuring transparency values are within valid ranges) and imposes limits to prevent errors.

---

## How to Use Presentation Configurations

### Step 1: Initialize Presentation Configurations
Initialize the abstraction using a configuration provider to load default settings.

#### Example Code:
```cpp
void PresentationConfig::init(const common::ConfigProvider* configProvider) {
    m_windowSize.m_w = configProvider->getInt("WINDOW.WIDTH", 1280);
    m_windowSize.m_h = configProvider->getInt("WINDOW.HEIGHT", 720);
    m_fontName = configProvider->get("FONT.NAME", "Bitstream Vera Sans Mono");
}
```

**Explanation**:
- `configProvider`: Supplies configuration values for window size and font settings.
- `m_windowSize`: Sets the width and height of the rendering window.
- `m_fontName`: Retrieves the font name for subtitle rendering.

---

### Step 2: Adjust Transparency
Set the transparency level for subtitle backgrounds using the configuration provider.

#### Example Code:
```cpp
void PresentationConfig::setTransparency(const common::ConfigProvider* configProvider) {
    m_backgroundAlpha = configProvider->getInt("BG_ALPHA", 255);
}
```

**Explanation**:
- `BG_ALPHA`: Specifies the transparency level (255 = fully opaque, 0 = fully transparent).
- `m_backgroundAlpha`: Stores the transparency value for rendering.

---

### Step 3: Validate and Apply Settings
Ensure all settings are within valid ranges before applying them.

#### Example Code:
```cpp
void PresentationConfig::validateSettings() {
    if (m_backgroundAlpha < 0 || m_backgroundAlpha > 255) {
        m_backgroundAlpha = 255; // Default to fully opaque
    }
}
```

**Explanation**:
- `validateSettings`: Checks transparency values to ensure they are within the valid range (0–255).
- If the value is invalid, it defaults to 255.

---

## Internal Implementation

### Step-by-Step Workflow

Below is a high-level overview of how Presentation Configurations manage and apply settings:

```mermaid
sequenceDiagram
    participant App as Application
    participant Config as ConfigProvider
    participant Presentation as PresentationConfig
    participant Renderer as Renderer
    
    App->>Config: Request Settings
    Config->>Presentation: Provide Configuration Values
    Presentation->>Presentation: Validate and Store Settings
    Presentation->>Renderer: Apply Presentation Configurations
```

**Explanation**:
1. The application requests settings from the configuration provider.
2. The configuration provider supplies values, which are validated and stored by Presentation Configurations.
3. The validated settings are applied to the renderer, ensuring proper subtitle and teletext rendering.

---

### Code References

#### 1. Initializing Presentation Configurations
File: `subttxrend-common/src/PresentationConfig.cpp`

The `init` function initializes the abstraction with default values.

#### Example Code:
```cpp
void PresentationConfig::init(const common::ConfigProvider* configProvider) {
    m_windowSize.m_w = configProvider->getInt("WINDOW.W", 1280);
    m_windowSize.m_h = configProvider->getInt("WINDOW.H", 720);
    m_fontName = configProvider->get("FONT.NAME", "Bitstream Vera Sans Mono");
}
```

**Explanation**:
- The function retrieves window size and font settings from the configuration provider.

---

#### 2. Adjusting Transparency
File: `subttxrend-common/src/PresentationConfig.cpp`

The `setTransparency` function applies transparency settings.

#### Example Code:
```cpp
void PresentationConfig::setTransparency(const common::ConfigProvider* configProvider) {
    m_backgroundAlpha = configProvider->getInt("BG_ALPHA", 255);
}
```

**Explanation**:
- The function retrieves and stores the transparency level for rendering.

---

#### 3. Validating Settings
File: `subttxrend-common/src/PresentationConfig.cpp`

The `validateSettings` function ensures all values are within valid ranges.

#### Example Code:
```cpp
void PresentationConfig::validateSettings() {
    if (m_backgroundAlpha < 0 || m_backgroundAlpha > 255) {
        m_backgroundAlpha = 255; // Default to fully opaque
    }
}
```

**Explanation**:
- This function checks transparency levels and resets invalid values to the default.

---

## Summary

In this chapter, we introduced **Presentation Configurations**, an abstraction for managing advanced rendering settings for subtitles and teletext. We explored how to initialize these configurations, adjust transparency, and validate settings to ensure proper rendering.

In the next chapter, we will delve into [Subtitle Protocols](10_subtitle_protocols_.md), which focuses on handling communication protocols for subtitle data.

[Next Chapter: Subtitle Protocols](10_subtitle_protocols_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)