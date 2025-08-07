# SmartEventLogger.Log method (1 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (2 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, byte[] rawData)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (3 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (4 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string source, string message)
```

| parameter | description |
| --- | --- |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (5 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, byte[] rawData)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (6 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (7 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, int maxKilobytes, int retentionDays)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (8 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string sourceName, string message, EventLogEntryType eventType)
```

| parameter | description |
| --- | --- |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (9 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string sourceName, string message)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (10 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, byte[] rawData)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (11 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int maxKilobytes, 
    int retentionDays)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (12 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, short category)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (13 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, int maxKilobytes, int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (14 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string sourceName, string message, EventLogEntryType eventType, int eventID)
```

| parameter | description |
| --- | --- |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (15 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string sourceName, string message, 
    EventLogEntryType eventType)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (16 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int maxKilobytes, 
    int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (17 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, int maxKilobytes, 
    int retentionDays)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (18 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, short category, 
    byte[] rawData)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (19 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string sourceName, string message, EventLogEntryType eventType, int eventID, 
    short category)
```

| parameter | description |
| --- | --- |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (20 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string sourceName, string message, 
    EventLogEntryType eventType, int eventID)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (21 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, int maxKilobytes, 
    int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (22 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, short category, 
    int maxKilobytes, int retentionDays)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (23 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string sourceName, string message, EventLogEntryType eventType, int eventID, 
    short category, byte[] rawData)
```

| parameter | description |
| --- | --- |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (24 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string sourceName, string message, 
    EventLogEntryType eventType, int eventID, short category)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (25 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, short category, 
    byte[] rawData, int maxKilobytes, int retentionDays)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (26 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, short category, 
    int maxKilobytes, int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (27 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string source, string message, EventLogEntryType eventType, 
    int eventID, short category, byte[] rawData)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (28 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message, EventLogEntryType eventType, int eventID, short category, 
    byte[] rawData, int maxKilobytes, int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (29 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string source, string message, EventLogEntryType eventType, int eventID, 
    short category, byte[] rawData, int maxKilobytes, int retentionDays)
```

| parameter | description |
| --- | --- |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (30 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string machineName, string logName, string source, string message, 
    EventLogEntryType eventType, int eventID, short category, byte[] rawData)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (31 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string sourceName, string message, EventLogEntryType eventType, int eventID, 
    short category, byte[] rawData, int maxKilobytes, int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (32 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string source, string message, EventLogEntryType eventType, 
    int eventID, short category, byte[] rawData, int maxKilobytes, int retentionDays)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (33 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string machineName, string logName, string source, string message, 
    EventLogEntryType eventType, int eventID, short category, byte[] rawData, int maxKilobytes)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (34 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string logName, string sourceName, string message, 
    EventLogEntryType eventType, int eventID, short category, byte[] rawData, int maxKilobytes, 
    int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| sourceName | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (35 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string machineName, string logName, string source, string message, 
    EventLogEntryType eventType, int eventID, short category, byte[] rawData, int maxKilobytes, 
    int retentionDays)
```

| parameter | description |
| --- | --- |
| logName | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (36 of 36)

Writes an entry (or entries) to the Windows Event Log using the specified parameters.

```csharp
public static void Log(string _machineName, string _logName, string sourceName, string message, 
    EventLogEntryType eventType, int eventID, short category, byte[] rawData, int maxKilobytes, 
    int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| _machineName | The name of the machine where the event log resides. Use `"."` for the local machine. If `null` or empty, the local machine is used by default, or the value of the [`MachineName`](net472_EventLogHelper_SmartEventLogger_MachineName) property if set. |
| _logName | The name of the event log (e.g., `"Application"`, `"System"`, or a custom log name). If `null` or empty, the value of the [`LogName`](net472_EventLogHelper_SmartEventLogger_LogName) property is used. |
| sourceName | The source name for the event entry. If `null` or empty, a source is auto-generated from the calling method's namespace, class, and method name. If the resulting name exceeds 254 characters, it will be truncated. |
| message | The message to log. If `null` or empty, a default message is used. If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `false` (default), messages longer than 32,766 characters are truncated and suffixed with the [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) (e.g., `"... [TRUNCATED]"`). If [`AllowMultiEntryMessages`](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) is `true`, long messages are split into multiple event entries, each prefixed with part information (e.g., `[Part 1/3]`) and intermediate entries are suffixed with the [`ContinuationMarker`](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) (e.g., `" ..."`) to indicate continuation. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If invalid, `Information` is used. |
| eventID | The numeric event identifier. Application-defined and useful for grouping related events. |
| category | The category ID for the event. Use 0 if not applicable. |
| rawData | Optional binary data to associate with the event. Can be `null`. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only applies when creating a new log. Range: 64 KB – 4 GB. |
| retentionDays | The number of days entries should be retained. 0 means entries are kept indefinitely. Applies only when creating a new log. |
| writeInitEntry | Whether to write an initialization entry when a new log is created. |

## Remarks

If the specified event log or source does not exist, they are created automatically using the provided parameters.

This method handles safe formatting, validation, and optional message splitting to avoid truncation of diagnostic content.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

<!-- DO NOT EDIT: generated by xmldocmd for EventLogHelper.dll -->


