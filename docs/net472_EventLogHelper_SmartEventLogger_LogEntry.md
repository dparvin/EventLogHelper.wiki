# SmartEventLogger.LogEntry method (1 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (2 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, byte[] rawData)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| rawData | Optional binary data to associate with the log entry. This can be `null` if unused. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (3 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (4 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, int eventID)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventID | A numeric identifier for the event. This value is application-defined and can be used for categorizing or filtering related log entries. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (5 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, short category)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| category | A numeric category for the event. This is typically used in categorized views of the Event Log. Use 0 if no category is needed. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (6 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType, 
    byte[] rawData)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |
| rawData | Optional binary data to associate with the log entry. This can be `null` if unused. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (7 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType, 
    int eventID)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |
| eventID | A numeric identifier for the event. This value is application-defined and can be used for categorizing or filtering related log entries. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (8 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType, 
    short category)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |
| category | A numeric category for the event. This is typically used in categorized views of the Event Log. Use 0 if no category is needed. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (9 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType, 
    int eventID, byte[] rawData)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |
| eventID | A numeric identifier for the event. This value is application-defined and can be used for categorizing or filtering related log entries. |
| rawData | Optional binary data to associate with the log entry. This can be `null` if unused. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (10 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType, 
    int eventID, short category)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |
| eventID | A numeric identifier for the event. This value is application-defined and can be used for categorizing or filtering related log entries. |
| category | A numeric category for the event. This is typically used in categorized views of the Event Log. Use 0 if no category is needed. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.LogEntry method (11 of 11)

Writes a log entry to the specified EventLog with the given parameters.

```csharp
public static void LogEntry(this EventLog eventLog, string message, EventLogEntryType eventType, 
    int eventID, short category, byte[] rawData)
```

| parameter | description |
| --- | --- |
| eventLog | The EventLog instance to which the entry will be written. This must be properly initialized with a valid log name and source. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless a custom truncation marker is configured. If the message does not start with a square bracket, it is automatically prefixed with the source name in brackets (e.g., `[MySource]`). |
| eventType | The type of event to log. Acceptable values include Error, Warning, and Information. If an unrecognized value is provided, the event is logged as Information. |
| eventID | A numeric identifier for the event. This value is application-defined and can be used for categorizing or filtering related log entries. |
| category | A numeric category for the event. This is typically used in categorized views of the Event Log. Use 0 if no category is needed. |
| rawData | Optional binary data to associate with the log entry. This can be `null` if unused. |

## Remarks

This method uses configured or default values for formatting and fallbacks. The message is normalized and validated prior to writing. If you are using a test environment, an alternate writer can be configured to intercept and test log output without writing to the system Event Log.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

<!-- DO NOT EDIT: generated by xmldocmd for EventLogHelper.dll -->


