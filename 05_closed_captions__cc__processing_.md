# Chapter 5: Closed Captions (CC) Processing

In the previous chapter, [DVBSub Decoding](04_dvbsub_decoding_.md), we explored how DVB subtitle streams are decoded and rendered. Now, we turn our attention to **Closed Captions (CC) Processing**, which is fundamental for ensuring accessibility in video content by providing textual representation of spoken dialogue and audio cues.

---

## Introduction

Closed Captions (CC) Processing in the `subtec-app` project is designed to handle **CEA-608** and **CEA-708** closed captions. These captions are widely used in television broadcasting to provide subtitles for accessibility, especially for users who are deaf or hard of hearing.

### Key Problem

CEA-608 and CEA-708 captions are transmitted as part of the video signal and require specialized processing to decode and display. The **Closed Captions (CC) Processing** abstraction in `subtec-app` addresses the following challenges:

1. **Parsing**: Extracting and interpreting closed caption data from the video stream.
2. **Rendering**: Converting the parsed caption data into text visible on the screen.
3. **Handling States**: Managing different caption display modes (e.g., roll-up, pop-on, paint-on) as specified by the CEA standards.

### Use Case

Consider a live news broadcast with closed captions. As the news anchor speaks, the captions must be displayed in real time, following the correct mode (e.g., rolling text for live speech). The **CC Processing** abstraction ensures that captions are parsed, rendered, and synchronized seamlessly with the broadcast.

---

## Key Concepts

### 1. **CEA-608 and CEA-708 Standards**
- **CEA-608**: An older standard used for analog TV. It supports basic text styles and limited color options.
- **CEA-708**: A newer standard for digital TV that provides enhanced styling, multiple fonts, and better positioning controls.

### 2. **Caption Modes**
Closed captions can be displayed in the following modes:
- **Roll-up**: Text scrolls up line by line, commonly used for live broadcasts.
- **Pop-on**: Text appears all at once, often used for pre-recorded content.
- **Paint-on**: Text is displayed character by character, creating an animated effect.

### 3. **Control Codes**
CEA-608 captions include control codes to manage text alignment, color, and special effects like underlining or flashing text.

### 4. **Windows**
CEA-708 captions use "windows" to specify regions on the screen where text will appear. Windows can include attributes like background color, transparency, and text alignment.

---

## How to Use Closed Captions Processing

### Step 1: Initialize the Parser
The CC parser must be initialized to process incoming caption data.

#### Example Code:
```cpp
void CommandParser::reset608CaptionState() {
    m_608CaptionState = CaptionState_Idle;
    m_requested608Channel = ChannelNone;
}
```

**Explanation**:  
- `m_608CaptionState`: Tracks the current caption mode (e.g., roll-up, pop-on).  
- `m_requested608Channel`: Indicates the selected closed caption channel.  
This function resets the parser to its default state.

---

### Step 2: Process Caption Data
Feed closed caption data to the parser for decoding.

#### Example Code:
```cpp
void CommandParser::process608Data(uint32_t channel, CcData::CcType ccType, uint8_t data1, uint8_t data2) {
    if (!check608Parity(data1) || !check608Parity(data2)) return;
    process608Char(data1);
    process608Char(data2);
}
```

**Explanation**:  
- `channel`: Specifies which caption channel (e.g., CC1, CC2) the data belongs to.  
- `data1` and `data2`: Closed caption data bytes.  
- `check608Parity`: Ensures data integrity by verifying the parity bit.  
The function decodes the caption data and processes each character.

---

### Step 3: Render Captions
Display the processed captions on the screen.

#### Example Code:
```cpp
void CommandParser::set608WindowCursor(uint32_t row, uint32_t col) {
    m_proc->setPenLocation(row, col);
}
```

**Explanation**:  
- `row` and `col`: Specify the cursor's position in the caption window.  
- `setPenLocation`: Moves the cursor to the desired position before rendering the caption text.

---

## Internal Implementation

### Step-by-Step Workflow

Below is a high-level workflow of how the **CC Processing** abstraction parses and renders closed captions:

```mermaid
sequenceDiagram
    participant App as Application
    participant Parser as CC Parser
    participant Renderer as Graphics Renderer
    
    App->>Parser: Initialize Parser
    Parser->>Renderer: Setup Rendering Context
    
    App->>Parser: Provide Caption Data
    Parser->>Parser: Decode Caption Data
    Parser->>Renderer: Render Captions
```

---

### Code References

#### 1. Parsing Caption Data
File: `subttxrend-cc/src/CcCommandParser.cpp`  

The `process608Data` function decodes CEA-608 control codes and characters.

#### Example Code:
```cpp
void CommandParser::process608Data(uint32_t channel, CcData::CcType ccType, uint8_t data1, uint8_t data2) {
    if (channel != m_requested608Channel) reset608CaptionState();
    if (!check608Parity(data1) || !check608Parity(data2)) return;
    process608Char(data1);
    process608Char(data2);
}
```

**Explanation**:  
- The function checks if the provided channel matches the currently selected one.  
- It validates the parity of the data before processing the characters.

---

#### 2. Rendering Captions
File: `subttxrend-cc/src/CcCommand608Parser.cpp`  

The `set608WindowCursor` function positions the cursor for rendering.

#### Example Code:
```cpp
void CommandParser::set608WindowCursor(uint32_t row, uint32_t col) {
    m_proc->setPenLocation(row, col);
}
```

**Explanation**:  
- This function moves the cursor to the specified row and column within the caption window.

---

#### 3. Handling Caption Modes
File: `subttxrend-cc/src/CcCommand608Parser.cpp`

The `process608CaptionControl` function manages different caption modes (e.g., roll-up, pop-on).

#### Example Code:
```cpp
void CommandParser::process608CaptionControl(uint8_t c1, uint8_t control) {
    switch (control) {
        case CaptionControlRU2: m_608CaptionState = CaptionState_RollUp2; break;
        case CaptionControlEOC: m_608CaptionState = CaptionState_PopOn2; break;
    }
}
```

**Explanation**:  
- `CaptionControlRU2`: Activates the roll-up mode with 2 lines.  
- `CaptionControlEOC`: Ends the current caption and switches to pop-on mode.

---

## Summary

In this chapter, we explored the **Closed Captions (CC) Processing** abstraction, which parses and renders CEA-608/CEA-708 captions. We learned about caption modes, control codes, and how the abstraction processes and displays captions. This ensures accessibility and a seamless viewing experience for users.

In the next chapter, we will delve into [Graphics Rendering](06_graphics_rendering_.md), which focuses on the lower-level details of drawing subtitles and captions on the screen.

[Next Chapter: Graphics Rendering](06_graphics_rendering_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)