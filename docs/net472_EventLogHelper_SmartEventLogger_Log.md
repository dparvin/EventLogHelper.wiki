# SmartEventLogger.Log method (1 of 36)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string message)
```

| parameter | description |
| --- | --- |
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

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
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |
| eventID | The numeric event identifier for the log entry. This is application-defined and may be used to group similar events. |
| category | The category for the event, if applicable. This is typically used in categorized event views. |
| rawData | Optional binary data to include with the log entry. Can be `null` if not used. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (36 of 36)

Writes an entry to the Windows Event Log using the specified parameters.

```csharp
public static void Log(string _machineName, string _logName, string sourceName, string message, 
    EventLogEntryType eventType, int eventID, short category, byte[] rawData, int maxKilobytes, 
    int retentionDays, bool writeInitEntry)
```

| parameter | description |
| --- | --- |
| _machineName | The name of the machine where the event log resides. Use `"."` to refer to the local machine. If `null` or empty, the local machine is used by default, or the value in `MachinName` if set. |
| _logName | The name of the event log to write to (e.g., `"Application"`, `"System"`, or a custom log name). If `null` or empty, the value of the static `LogName` property is used. |
| sourceName | The source name to associate with the event log entry. If `null` or empty, a source is automatically generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to write to the event log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with `"... [TRUNCATED]"` unless multi-entry logging is enabled. The message is automatically wrapped with the source name if it does not start with a square bracket. |
| eventType | The type of event. Valid values are Error, Warning, and Information. If an invalid value is passed, `Information` is used. |
| eventID | The numeric event identifier. This is application-defined and can be used for grouping or filtering related events. |
| category | The event category. This can be used in categorized event log views. Set to 0 if unused. |
| rawData | Optional binary data to associate with the event entry. Can be `null`. |
| maxKilobytes | The maximum size of the event log in kilobytes. Only used when creating a new log. Must be between 64 KB and 4 GB. If 0 or negative, the system default is used. |
| retentionDays | The number of days to retain event log entries. If 0, events are retained indefinitely. Only used when creating a new log. |
| writeInitEntry | Indicates whether an initialization entry should be written when a new log is created. |

## Remarks

If the specified log or source does not exist, they are automatically created.

This method ensures the message is formatted consistently and applies truncation if needed. If [`TruncationMarker`](net472_EventLogHelper_SmartEventLogger_TruncationMarker) is set, it is used instead of the default `"... [TRUNCATED]"`.

This method uses the configured _writer to write the event.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

<!-- DO NOT EDIT: generated by xmldocmd for EventLogHelper.dll -->


