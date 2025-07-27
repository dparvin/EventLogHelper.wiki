# SmartEventLogger.Log method (1 of 18)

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

# SmartEventLogger.Log method (2 of 18)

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

# SmartEventLogger.Log method (3 of 18)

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

# SmartEventLogger.Log method (4 of 18)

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

# SmartEventLogger.Log method (5 of 18)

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

# SmartEventLogger.Log method (6 of 18)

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

# SmartEventLogger.Log method (7 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string source, string message, EventLogEntryType eventType)
```

| parameter | description |
| --- | --- |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (8 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string log, string source, string message)
```

| parameter | description |
| --- | --- |
| log | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (9 of 18)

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

# SmartEventLogger.Log method (10 of 18)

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

# SmartEventLogger.Log method (11 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string source, string message, EventLogEntryType eventType, int eventID)
```

| parameter | description |
| --- | --- |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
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

# SmartEventLogger.Log method (12 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string log, string source, string message, EventLogEntryType eventType)
```

| parameter | description |
| --- | --- |
| log | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
| message | The message to log. If `null` or empty, a default message is used. Messages longer than 32,766 characters are truncated and suffixed with "… &lt;truncated&gt;" unless multi-entry logging is enabled. |
| eventType | The type of event to log. Valid values are Error, Warning, and Information. If an invalid value is passed, the event is logged as `Information`. |

## Remarks

If the specified log or source does not exist, they are created automatically. The message is automatically wrapped in square brackets with the source name if it does not already include them, and ends with a period.

## See Also

* class [SmartEventLogger](net472_EventLogHelper_SmartEventLogger)
* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)

---

# SmartEventLogger.Log method (13 of 18)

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

# SmartEventLogger.Log method (14 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string source, string message, EventLogEntryType eventType, int eventID, 
    short category)
```

| parameter | description |
| --- | --- |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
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

# SmartEventLogger.Log method (15 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string log, string source, string message, EventLogEntryType eventType, 
    int eventID)
```

| parameter | description |
| --- | --- |
| log | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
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

# SmartEventLogger.Log method (16 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string source, string message, EventLogEntryType eventType, int eventID, 
    short category, byte[] rawData)
```

| parameter | description |
| --- | --- |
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

# SmartEventLogger.Log method (17 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string log, string source, string message, EventLogEntryType eventType, 
    int eventID, short category)
```

| parameter | description |
| --- | --- |
| log | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
| source | The source of the log entry. If `null` or empty, a default source is generated using the calling method's namespace, class, and method name. If the source exceeds 254 characters, it is automatically truncated. |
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

# SmartEventLogger.Log method (18 of 18)

Writes an entry to the Windows Event Log using the provided parameters.

```csharp
public static void Log(string log, string source, string message, EventLogEntryType eventType, 
    int eventID, short category, byte[] rawData)
```

| parameter | description |
| --- | --- |
| log | The name of the event log to write to (e.g., "Application", "System", or a custom log name). If `null` or empty, "Application" is used by default. |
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

<!-- DO NOT EDIT: generated by xmldocmd for EventLogHelper.dll -->


