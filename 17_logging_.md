# Chapter 17: Logging

In the previous chapter, [Database and Caching](16_database_and_caching_.md), we explored how teletext pages and subtitle data are stored and retrieved efficiently to ensure smooth user experiences. Now, we turn our focus to **Logging**, an abstraction that provides critical infrastructure for debugging and runtime analysis across the codebase. This chapter will explain how logging works, its importance, and how you can use it effectively in the `subtec-app` project.

---

## Introduction

Logging is a foundational tool for monitoring and troubleshooting software systems. It serves as a runtime window into the application's behavior, helping developers understand what is happening inside the system. Logging is particularly important in complex projects like `subtec-app`, where multiple components work together to process subtitle and teletext data.

### Motivation

Consider a scenario where a developer is debugging a teletext rendering issue. The subtitles are misaligned, and the teletext pages are not loading as expected. Without proper logging, identifying the root cause could involve combing through code manually or reproducing the issue repeatedly. 

With **Logging**, developers can:
1. Track critical events, such as errors or warnings.
2. Measure performance by timing specific operations.
3. Debug complex workflows by visualizing execution paths.

Logging in `subtec-app` is implemented using a structured framework that supports multiple logging levels (e.g., `FATAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, `TRACE`) and provides flexibility for message formatting, grouping, and backend integration.

---

## Key Concepts

### 1. **Logging Levels**
Logging levels define the severity or importance of a message:
- **`FATAL`**: Critical errors that cause the application to terminate.
- **`ERROR`**: Recoverable errors that impact functionality.
- **`WARNING`**: Potential issues that may cause problems but have not yet failed.
- **`INFO`**: Informational messages about application state or events.
- **`DEBUG`**: Detailed messages for debugging purposes.
- **`TRACE`**: Extremely fine-grained messages, often used for performance measurement.

### 2. **Logger Instances**
A logger instance represents a logging context for a specific component or element in the application. Each logger is uniquely identified and can send messages to different backends (e.g., console, file, or RDK logging).

### 3. **Timing**
Timing is a specialized feature of logging that measures the duration of specific operations. It helps developers analyze performance bottlenecks by outputting timing information for critical sections of the code.

### 4. **Log Backends**
Log messages can be routed to different backends based on configuration:
- **Standard Output (Std)**: Sends log messages to the console.
- **RDK Logger**: Integrates with the RDK logging framework for advanced logging capabilities.

---

## How to Use Logging

### Step 1: Create a Logger
To start logging, create a logger instance for your component or element.

#### Example Code:
```cpp
Logger logger("Teletext", "Renderer", nullptr);
```

**Explanation**:
- `"Teletext"`: The name of the component (e.g., Teletext engine).
- `"Renderer"`: The specific element within the component (e.g., Renderer logic).
- `nullptr`: Optional context information for the logger.

---

### Step 2: Log Messages
Use the logger instance to send messages at different logging levels.

#### Example Code:
```cpp
logger.info("Teletext page rendered successfully.");
logger.error("Failed to decode teletext packet.");
```

**Explanation**:
- `info`: Logs an informational message about successful rendering.
- `error`: Logs an error message when a packet fails to decode.

---

### Step 3: Measure Timing
Use the `timing` feature to measure the duration of specific operations.

#### Example Code:
```cpp
auto timing = logger.timing("Render teletext page");
renderer.render(pageData);
```

**Explanation**:
- `timing("Render teletext page")`: Starts timing the "Render teletext page" operation.
- `renderer.render(pageData)`: Executes the rendering logic while timing is active.

---

### Step 4: Use Logging Levels
Log messages selectively based on their severity.

#### Example Code:
```cpp
if (logger.isEnabled(LoggerLevel::DEBUG)) {
    logger.debug("Processing teletext row 5.");
}
```

**Explanation**:
- `isEnabled`: Checks whether logging is enabled for the `DEBUG` level.
- `debug`: Logs a debugging message if the `DEBUG` level is enabled.

---

## Internal Implementation

### Step-by-Step Workflow

Here’s a simplified overview of how the logging abstraction works when a message is sent:

```mermaid
sequenceDiagram
    participant App as Application
    participant Logger as Logger Instance
    participant Executor as Logger Executor
    participant Backend as Logging Backend
    
    App->>Logger: Send Message (e.g., INFO)
    Logger->>Executor: Format and Dispatch Message
    Executor->>Backend: Route to Logging Backend
    Backend-->>Executor: Confirm Delivery
    Executor-->>Logger: Complete Logging
```

**Explanation**:
1. The application sends a log message using the logger instance.
2. The logger formats the message and dispatches it to the executor.
3. The executor forwards the message to the appropriate logging backend.
4. The backend processes the message (e.g., writes it to the console or sends it to RDK logging).

---

### Code References

#### 1. Sending a Log Message
File: `subttxrend-common/src/Logger.cpp`

The `sendMessage` method sends a message to the executor for processing.

#### Example Code:
```cpp
void Logger::sendMessage(LoggerLevel level, std::string const& s) {
    m_executor->printMessage(level, s);
}
```

**Explanation**:
- `level`: The logging level (e.g., `INFO`, `ERROR`).
- `s`: The message to be logged.
- Sends the message to the executor for delivery.

---

#### 2. Measuring Timing
File: `subttxrend-common/src/Logger.cpp`

The `Timing` class measures the duration of an operation.

#### Example Code:
```cpp
Timing::Timing(const LoggerExecutor* exe, std::string s, LoggerLevel l, void* ctx)
    : executor{exe}, context{ctx}, str{std::move(s)}, level{l}, start{std::chrono::steady_clock::now()}
{
    if (executor->isEnabled(level)) {
        executor->printMessage(level, "[" + str + "] Timing started.");
    }
}
```

**Explanation**:
- Initializes timing with the start time and logs a message indicating the operation has started.

---

#### 3. Log Backends
File: `subttxrend-common/src/LoggerBackendRdk.cpp`

The `LoggerBackendRdk` class integrates with RDK logging.

#### Example Code:
```cpp
void LoggerBackendRdk::printMessage(LoggerLevel level,
                                    const char* groupName,
                                    const std::string& component,
                                    const std::string& element,
                                    const std::string& message) {
    RDK_LOG(convertLevel(level), groupName, "[%s::%s] %s\n",
            component.c_str(), element.c_str(), message.c_str());
}
```

**Explanation**:
- Converts the logging level to RDK format and sends the message for processing.

---

## Summary

In this chapter, we explored **Logging**, which provides critical infrastructure for debugging and runtime analysis across the `subtec-app` codebase. We learned how to create logger instances, log messages at different levels, measure timing, and integrate with logging backends like RDK. This abstraction enables developers to monitor and troubleshoot the application effectively.

In the next chapter, we will explore [JSON Utilities](18_json_utilities_.md), which focuses on handling JSON data for configuration and runtime processing.

[Next Chapter: JSON Utilities](18_json_utilities_.md)

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)