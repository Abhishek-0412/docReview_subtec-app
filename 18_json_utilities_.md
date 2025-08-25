# Chapter 18: JSON Utilities

In the previous chapter, [Logging](17_logging_.md), we explored how to monitor and debug application behavior using structured logging. In this chapter, we shift our focus to **JSON Utilities**, an abstraction designed to handle JSON parsing and encoding for configurations and runtime communications within `subtec-app`. This chapter will guide you through its purpose, usage, and internal workings.

---

## Introduction

JSON (JavaScript Object Notation) is a widely used format for data exchange and configuration. Its lightweight, human-readable structure makes it an ideal choice for representing hierarchical or structured data. In `subtec-app`, JSON is frequently used to:

- Configure settings for various components.
- Exchange data in runtime communications, such as enabling/disabling features.

### Motivation

Consider a scenario where a user toggles the subtitle or teletext "mute" setting in the application. This action generates a JSON payload like the following:

```json
{
    "muted": true
}
```

The system needs to:
1. Parse this JSON payload to extract the `muted` value.
2. Validate the data for correctness.
3. Use the parsed data to update the application's state.

Similarly, when the application needs to send the status of a feature (e.g., whether subtitles are muted), it must encode this information into a JSON response.

The **JSON Utilities** abstraction simplifies these tasks by:
- Providing robust methods for parsing JSON data into usable objects.
- Validating JSON structures and reporting errors.
- Encoding structured data back into JSON format for communication.

---

## Key Concepts

### 1. **Parsing JSON**
Parsing involves converting a raw JSON string into a structured format that the application can use. This includes:
- Extracting values based on a specific path (e.g., `"muted"`).
- Handling JSON arrays and nested objects.

### 2. **Encoding JSON**
Encoding involves converting structured data (e.g., `bool`, `int`, `string`) back into a JSON string for communication. This ensures the data is correctly formatted for external systems or components.

### 3. **Validation**
Validation ensures the JSON data conforms to the expected structure, such as checking if required fields are present.

### 4. **Error Handling**
Errors during parsing or encoding are logged, ensuring developers can debug issues efficiently.

---

## How to Use JSON Utilities

### Step 1: Parse JSON Data
To parse JSON data, create a `JsonData` object with the raw JSON string. Use the `get` method to retrieve specific values.

#### Example Code:
```cpp
JsonData json("{\"muted\": true}");
if (json.isValid()) {
    bool muted = json.get("muted") == "true";
}
```

**Explanation**:
- `JsonData` initializes with the raw JSON string.
- `isValid()` checks if the JSON was parsed successfully.
- `get("muted")` retrieves the value of the `muted` field (as a string). In this case, it returns `"true"`, which is converted to a boolean.

---

### Step 2: Check if a Path Exists
Use the `check` method to verify whether a specific path exists in the JSON data.

#### Example Code:
```cpp
if (json.check("muted")) {
    logger.info("The 'muted' field exists.");
}
```

**Explanation**:
- `check("muted")` returns `true` if the `muted` field is present in the JSON data.

---

### Step 3: Encode JSON Data
To create a JSON string from structured data, use methods like `EncodeSubtitleStatusResponse`.

#### Example Code:
```cpp
SubtitleStatus status{true, false, 1, 100, 200};
std::string jsonResponse = JsonHelper::EncodeSubtitleStatusResponse(status);
```

**Explanation**:
- `EncodeSubtitleStatusResponse` encodes the `status` object into a JSON string.
- The resulting JSON might look like:
  ```json
  {
      "started": true,
      "muted": false,
      "type": 1,
      "auxId1": 100,
      "auxId2": 200
  }
  ```

---

### Step 4: Handle Errors
When parsing or encoding fails, errors are logged automatically.

#### Example Code:
```cpp
JsonData invalidJson("{invalid}");
if (!invalidJson.isValid()) {
    logger.error("Failed to parse JSON data.");
}
```

**Explanation**:
- If the JSON string is invalid, `isValid()` returns `false`, and an error message is logged.

---

## Internal Implementation

### Step-by-Step Workflow: Parsing JSON Data

Below is an example of how the **JSON Utilities** abstraction processes JSON data:

```mermaid
sequenceDiagram
    participant App as Application
    participant JsonParser as Json Utilities
    participant Logger as Logger
    
    App->>JsonParser: Parse JSON String
    JsonParser->>Logger: Log Parsing Start
    JsonParser->>JsonParser: Validate JSON Structure
    JsonParser-->>App: Parsed JSON or Error
    JsonParser->>Logger: Log Result
```

**Explanation**:
1. The application sends a raw JSON string to the `JsonData` class for parsing.
2. The parser logs the start of the operation.
3. If the JSON is valid, it is parsed into a structured object. Otherwise, an error is logged.
4. The application receives the parsed object or an error.

---

### Code References

#### 1. JSON Parsing
File: `subttxrend-common/src/JsonData.cpp`

The `Impl` constructor parses the JSON string and validates its structure.

#### Example Code:
```cpp
std::istringstream jsonStream{std::string(json, cutPos)};
read_json(jsonStream, m_data);
m_valid = true;
```

**Explanation**:
- `read_json` parses the string into a `ptree` object (`m_data`).
- `m_valid` is set to `true` if parsing succeeds.

---

#### 2. Retrieving Values
File: `subttxrend-common/src/JsonData.cpp`

The `get` method retrieves a value from the parsed JSON.

#### Example Code:
```cpp
std::string JsonData::get(const std::string& path) const noexcept {
    return m_data.get<std::string>(path);
}
```

**Explanation**:
- `path` specifies the key (e.g., `"muted"`).
- Returns the value as a string.

---

#### 3. JSON Encoding
File: `subttxrend-dbus/src/JsonHelper.cpp`

The `EncodeSubtitleStatusResponse` method encodes structured data into a JSON string.

#### Example Code:
```cpp
unique_json_t obj(json_pack("{s:b, s:i}", "started", status.m_started, "type", status.m_type));
unique_dump_t response(json_dumps(obj.get(), JSON_PRESERVE_ORDER));
return response.get();
```

**Explanation**:
- `json_pack` creates a JSON object with the specified fields.
- `json_dumps` converts the object into a JSON string.

---

## Summary

In this chapter, we explored **JSON Utilities**, which streamline JSON parsing and encoding for configuration and runtime communication in `subtec-app`. We learned how to parse JSON data, validate paths, encode structured data, and handle errors effectively. 

This concludes our journey through the `subtec-app` project. You now have a comprehensive understanding of its components and how they work together to process subtitles and teletext. Good luck applying this knowledge to your projects!

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)