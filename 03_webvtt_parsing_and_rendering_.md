# Chapter 3: WebVTT Parsing and Rendering

In the previous chapter, [Teletext Engine](02_teletext_engine_.md), we explored how teletext data is processed, including decoding packets and managing pages. Now, we turn our attention to **WebVTT Parsing and Rendering**, a powerful abstraction for handling WebVTT subtitle data.

---

## Introduction

WebVTT (Web Video Text Tracks) is a modern subtitle format widely used in web browsers, streaming platforms, and media applications. It provides a way to display subtitles, captions, and text overlays synchronized with video or audio content. WebVTT also supports advanced features like cue regions, styling, and positioning.

The **WebVTT Parsing and Rendering** abstraction in `subtec-app` is responsible for two primary tasks:

1. **Parsing**: Reading and interpreting WebVTT files to extract cues and regions.
2. **Rendering**: Displaying subtitles on the screen based on the timing, styling, and positioning of cues.

### Use Case

Imagine a video streaming application that supports multiple subtitle options. When a user selects "English Subtitles", the app needs to:

1. Parse the WebVTT file containing the subtitles.
2. Render the subtitles in sync with the video.

The **WebVTT Parsing and Rendering** abstraction solves this by providing a seamless pipeline for parsing and displaying WebVTT data.

---

## Key Concepts

### 1. **Cues**
Cues are the building blocks of WebVTT. Each cue represents a segment of text displayed at a specific time during playback. A cue includes:
- **Start time** and **end time**: Defines when the cue appears and disappears.
- **Text**: The subtitle content.
- **Styling**: Optional formatting, such as bold or italic text.

Example of a WebVTT cue:
```
00:00:01.000 --> 00:00:03.000
Welcome to the tutorial!
```

### 2. **Regions**
Regions define areas on the screen where cues can be displayed. For example, a cue region might limit subtitles to the lower third of the screen. Regions allow for advanced layout control, such as scrolling text or multi-line subtitles.

Example of a WebVTT region:
```
REGION
id:subtitles
width:50%
lines:3
regionanchor:0%,100%
viewportanchor:0%,90%
scroll:up
```

### 3. **Parsing**
Parsing involves reading a WebVTT file and converting it into a structured format (e.g., a list of cues and regions). This step ensures that each cue and region is interpreted correctly.

### 4. **Rendering**
Rendering involves drawing the parsed cues on the screen while respecting their timing, styling, and positioning. This step uses the graphics renderer to display subtitles seamlessly.

---

## Workflow: Parsing and Rendering WebVTT

The **WebVTT Parsing and Rendering** abstraction follows these steps:

### 1. **Initialization**
The rendering engine is initialized with configuration settings and a graphics window.

#### Example Code:
```cpp
void WebvttEngineImpl::init(const common::ConfigProvider* configProvider,
                          std::weak_ptr<gfx::Window> gfxWindowPtr) {
    m_config.init(configProvider);
    m_renderer = std::make_unique<WebVTTRenderer>(gfxWindowPtr, m_config);
    clear();
}
```
**Explanation**:  
- `configProvider`: Supplies configuration details such as font styles and colors.  
- `gfxWindowPtr`: Represents the graphical window where subtitles are rendered.

---

### 2. **Parsing WebVTT Data**
The engine parses the WebVTT file to extract cues and regions.

#### Example Code:
```cpp
std::tie(documentCueList, regionMap) = documentParser.parseCueList(ss, displayOffsetMs);
```
**Explanation**:  
- `ss`: Contains the WebVTT file as a string stream.  
- `documentCueList`: Stores the parsed list of cues.  
- `regionMap`: Stores the parsed map of regions.  

The `parseCueList` function reads the file, validates the WebVTT header, and extracts cues and regions.

---

### 3. **Rendering Cues**
The engine processes the parsed cues and renders them on the screen at the appropriate time.

#### Example Code:
```cpp
m_renderer->renderDocument(shownCues, m_cachedRegionMap);
```
**Explanation**:  
- `shownCues`: A list of cues currently visible on the screen.  
- `m_cachedRegionMap`: Contains regions for positioning the cues.  

The `renderDocument` function calculates the position, styling, and timing of each cue before rendering.

---

## Internal Implementation

### Step-by-Step Workflow

Here’s what happens under the hood when the engine parses and renders WebVTT data:

```mermaid
sequenceDiagram
    participant App as Application
    participant Engine as WebVTT Engine
    participant Parser as WebVTT Parser
    participant Renderer as Graphics Renderer
    
    App->>Engine: Initialize Engine
    Engine->>Renderer: Setup Graphics Window
    
    App->>Engine: Add WebVTT Data
    Engine->>Parser: Parse Cues and Regions
    Parser->>Engine: Return Cues and Regions
    
    App->>Engine: Start Rendering
    Engine->>Renderer: Render Cues on Screen
```

### Code References

#### Parsing WebVTT Files
File: `subttxrend-webvtt/src/WebVTTDocument.cpp`

The `WebVTTDocument` class handles parsing. It validates the WebVTT header, extracts cues and regions, and returns structured data.

#### Example Code:
```cpp
checkValidWebVTTHeader(ifile);
std::tie(documentCueList, regionMap) = parseCueList(ss, displayOffsetMs);
```
**Explanation**:  
- `checkValidWebVTTHeader`: Ensures the WebVTT file starts with a valid header.  
- `parseCueList`: Parses cues and regions from the file.

---

#### Rendering Cues
File: `subttxrend-webvtt/src/WebvttEngineImpl.cpp`

The `WebvttEngineImpl` class manages rendering. It calculates the position and styling of each cue and sends them to the graphics renderer.

#### Example Code:
```cpp
m_renderer->renderDocument(shownCues, m_cachedRegionMap);
```
**Explanation**:  
- `renderDocument`: Draws the cues on the screen using the graphics renderer.

---

## Summary

In this chapter, we explored the **WebVTT Parsing and Rendering** abstraction, which enables the seamless display of WebVTT subtitles. We covered key concepts like cues, regions, parsing, and rendering. By understanding this abstraction, you can effectively handle WebVTT subtitles in the `subtec-app` project.

In the next chapter, we will explore [DVBSub Decoding](04_dvbsub_decoding_.md), which focuses on handling DVB subtitle formats.

[Next Chapter: DVBSub Decoding](04_dvbsub_decoding_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)