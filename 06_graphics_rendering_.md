# Chapter 6: Graphics Rendering

In the previous chapter, [Closed Captions (CC) Processing](05_closed_captions__cc__processing_.md), we explored how closed captions are parsed and rendered to enhance accessibility. Now, we transition to **Graphics Rendering**, a vital abstraction that forms the foundation for displaying subtitles and teletext.

## Introduction

The **Graphics Rendering** abstraction provides low-level support for rendering subtitles and teletext. It encompasses font rendering, pixmap handling, and image-based operations necessary to bring visually rich subtitles to life. This layer ensures that subtitles, whether text-based or graphical, are accurately rendered with the intended layout, colors, and transparency.

### Key Problem

Rendering subtitles involves transforming the provided data—text, images, or both—into visuals that appear on the screen. The challenge lies in handling diverse subtitle formats, managing fonts, and processing graphical assets. The **Graphics Rendering** abstraction solves this by providing a unified interface for:
- Rendering fonts with precise character placement.
- Converting and displaying graphical subtitle data, such as pixmaps (pixel-based images).
- Ensuring compatibility across different devices and display resolutions.

### Use Case

Consider a video playback application that supports subtitles in multiple formats, including text-based and image-based subtitles. For example, a movie might use:
1. **Text subtitles** with a specific font, size, and color.
2. **Graphical subtitles** where the subtitle text is embedded in an image.

The **Graphics Rendering** abstraction ensures that these subtitles are displayed correctly, preserving formatting, alignment, and transparency.

---

## Key Concepts

To better understand **Graphics Rendering**, let’s break it down into its key components:

### 1. **Font Rendering**
Font rendering involves drawing text characters on the screen. This includes:
- Selecting the appropriate font.
- Determining character size and spacing.
- Rendering glyphs (individual characters) to create readable subtitles.

### 2. **Pixmap Handling**
Pixmaps represent graphical subtitle data as a grid of pixels. This component:
- Decodes pixmap data (e.g., from images or base64 strings).
- Converts the data into a format suitable for rendering.
- Handles transparency and background colors to ensure clean visuals.

### 3. **Transparency and Color Management**
Transparency ensures that subtitles do not obscure the video background. This involves:
- Detecting and handling invalid background colors in pixmaps.
- Applying transparency levels to subtitle overlays.

---

## How to Use Graphics Rendering

### Step 1: Render Text Using Fonts
To render text-based subtitles, initialize the font renderer and draw characters.

#### Example Code:
```cpp
GlyphRenderer renderer(library, pixmap, rect);
renderer.render(*face, glyphWidth, glyphHeight);
```

**Explanation**:
- `library`: The font rendering library (e.g., FreeType) used for glyph rendering.
- `pixmap`: The destination where the glyph will be drawn.
- `rect`: The area within the pixmap where the glyph will fit.
This draws a single character (`glyph`) within the specified rectangle.

---

### Step 2: Decode and Render Pixmaps
To render graphical subtitles, convert a base64-encoded string into a pixmap.

#### Example Code:
```cpp
std::unique_ptr<gfx::Bitmap> bmp = base64toPixmap(base64txt, true, nullptr);
```

**Explanation**:
- `base64txt`: The base64-encoded string representing the image data.
- `true`: Indicates that alpha transparency should be applied.
- This function decodes the base64 string into a pixmap (`bmp`) that can be rendered.

---

### Step 3: Handle Transparency in Pixmaps
Ensure that pixmaps with invalid background colors are corrected.

#### Example Code:
```cpp
findBgColorToDisable(bmp, colorToDisable);
```

**Explanation**:
- `bmp`: The pixmap being checked.
- `colorToDisable`: An output parameter that will store the detected invalid color.
This function identifies and replaces invalid background colors with transparency.

---

## Internal Implementation

### Step-by-Step Workflow

Here’s a simplified overview of how **Graphics Rendering** processes subtitles internally:

```mermaid
sequenceDiagram
    participant App as Application
    participant Font as Font Renderer
    participant Pixmap as Pixmap Handler
    participant Graphics as Graphics Renderer
    
    App->>Font: Load Font
    Font->>Graphics: Render Glyphs
    
    App->>Pixmap: Decode Base64 Pixmap
    Pixmap->>Graphics: Render Pixmap with Transparency
```

**Explanation**:
1. The application requests the rendering of a subtitle, either text-based or graphical.
2. The font renderer processes and renders glyphs for text-based subtitles.
3. The pixmap handler decodes and prepares graphical subtitle data for rendering.
4. The graphics renderer combines the processed data and displays it on the screen.

---

### Code References

#### 1. Font Rendering
File: `subttxrend-gfx/src/FontStripImpl.cpp`

The `GlyphRenderer` class manages the rendering of individual glyphs.

#### Example Code:
```cpp
void GlyphRenderer::setPixel(FT_Long x, FT_Long y, uint8_t value) {
    int dx = x + m_rect.m_x;
    int dy = y + m_rect.m_y;
    auto line = m_pixmap.getLine(dy) + dx;
    *line = value;
}
```

**Explanation**:
- `x`, `y`: Coordinates of the pixel within the glyph.
- `value`: The intensity of the pixel (e.g., brightness).
This function sets the pixel value in the pixmap at the specified coordinates.

---

#### 2. Pixmap Decoding
File: `subttxrend-gfx/src/Base64ToPixmap.cpp`

The `read_png` function decodes and processes PNG data for rendering.

#### Example Code:
```cpp
png_read_info(png_ptr, info_ptr);
png_set_palette_to_rgb(png_ptr);
png_read_update_info(png_ptr, info_ptr);
```

**Explanation**:
- `png_read_info`: Reads metadata about the PNG file.
- `png_set_palette_to_rgb`: Converts palette-based images to RGB format.
- `png_read_update_info`: Updates internal structures for rendering.
This prepares the PNG data for rendering as a pixmap.

---

#### 3. Transparency Handling
File: `subttxrend-gfx/src/Base64ToPixmap.cpp`

The `findBgColorToDisable` function detects and replaces invalid background colors.

#### Example Code:
```cpp
if (areColorsEqual(topLeft, topRight) && areColorsEqual(topLeft, bottomLeft)) {
    colorToDisable[0] = topLeft[0];
}
```

**Explanation**:
- This code checks if the corners of the pixmap have the same (invalid) color.
- If so, the invalid color is stored in `colorToDisable` for replacement.

---

## Summary

In this chapter, we explored **Graphics Rendering**, covering its key concepts, such as font rendering and pixmap handling. We learned how this abstraction decodes and renders subtitles, ensuring accurate visuals with proper transparency and formatting.

In the next chapter, we will dive into [Window and Region Management](07_window_and_region_management_.md), which focuses on managing the areas where subtitles and teletext are displayed.

[Next Chapter: Window and Region Management](07_window_and_region_management_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)