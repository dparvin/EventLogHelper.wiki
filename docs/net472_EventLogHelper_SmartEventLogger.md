# SmartEventLogger class

Provides high-level utilities for logging to the Windows Event Log in a simplified and customizable way.

```csharp
public sealed class SmartEventLogger
```

## Public Members

| name | description |
| --- | --- |
| static [AllowMultiEntryMessages](net472_EventLogHelper_SmartEventLogger_AllowMultiEntryMessages) { get; set; } | Gets or sets a value indicating whether messages that exceed the Event Log length limit should be split across multiple entries. |
| static [ContinuationMarker](net472_EventLogHelper_SmartEventLogger_ContinuationMarker) { get; set; } | Gets or sets the continuation marker used when splitting long messages across multiple event log entries. |
| static [CurrentLoggingLevel](net472_EventLogHelper_SmartEventLogger_CurrentLoggingLevel) { get; set; } | Gets or sets the minimum [`LoggingLevel`](net472_EventLogHelper.Enums_LoggingLevel) that must be met for log entries to be written. |
| static [IncludeSourceInMessage](net472_EventLogHelper_SmartEventLogger_IncludeSourceInMessage) { get; set; } | Gets or sets a value indicating whether to include the source in the message. |
| static [IsInitialized](net472_EventLogHelper_SmartEventLogger_IsInitialized) { get; } | Gets a value indicating whether this instance is initialized. |
| static [LoggingSeverity](net472_EventLogHelper_SmartEventLogger_LoggingSeverity) { get; set; } | Gets or sets the default [`LoggingSeverity`](net472_EventLogHelper_SmartEventLogger_LoggingSeverity) applied to log entries when no explicit severity is specified. |
| static [LogName](net472_EventLogHelper_SmartEventLogger_LogName) { get; set; } | Gets or sets the name of the Windows Event Log to write to (e.g., "Application", "System"). |
| static [MachineName](net472_EventLogHelper_SmartEventLogger_MachineName) { get; set; } | Gets or sets the name of the machine where log entries will be written. |
| static [MaxKilobytes](net472_EventLogHelper_SmartEventLogger_MaxKilobytes) { get; set; } | Gets or sets the maximum allowed size of the event log in kilobytes. |
| static [RetentionDays](net472_EventLogHelper_SmartEventLogger_RetentionDays) { get; set; } | Gets or sets the number of days event entries are retained before being overwritten. |
| static [SourceName](net472_EventLogHelper_SmartEventLogger_SourceName) { get; set; } | Gets or sets the name of the event source associated with log entries. |
| static [SourceResolutionBehavior](net472_EventLogHelper_SmartEventLogger_SourceResolutionBehavior) { get; set; } | Gets or sets the strategy used when resolving event sources that are registered under a different log than the one requested. |
| static [TruncationMarker](net472_EventLogHelper_SmartEventLogger_TruncationMarker) { get; set; } | Gets or sets the marker text used when a message is too long and must be truncated. |
| static [WriteInitEntry](net472_EventLogHelper_SmartEventLogger_WriteInitEntry) { get; set; } | Gets or sets a value indicating whether an informational entry should be written when a new log is created. |
| static [CanReadRegistryForLog](net472_EventLogHelper_SmartEventLogger_CanReadRegistryForLog)(…) | Determines if the current user has access (read or write) to the registry key for a given event log. |
| static [CanReadRegistryForLogAndSource](net472_EventLogHelper_SmartEventLogger_CanReadRegistryForLogAndSource)(…) | Checks if the current user has read access to the registry key for a specific event log source. |
| static [DefaultSource](net472_EventLogHelper_SmartEventLogger_DefaultSource)(…) | Attempts to determine a default source name for the given event log by inspecting the registry. (2 methods) |
| static [GetLog](net472_EventLogHelper_SmartEventLogger_GetLog)() | Gets the entry log class to use for writing to the event log. |
| static [GetLog](net472_EventLogHelper_SmartEventLogger_GetLog)(…) | Gets the entry log class to use for writing to the event log. (5 methods) |
| static [InitializeConfiguration](net472_EventLogHelper_SmartEventLogger_InitializeConfiguration)() | Reads configuration values from `App.config`, `Web.config`, or `appsettings.json` (depending on the target framework) and applies them to [`SmartEventLogger`](net472_EventLogHelper_SmartEventLogger) defaults. |
| static [IsSourceRegisteredToLog](net472_EventLogHelper_SmartEventLogger_IsSourceRegisteredToLog)(…) | Checks whether a specific source is registered to a specific event log on the specified machine. |
| static [Log](net472_EventLogHelper_SmartEventLogger_Log)(…) | Writes an entry to the Windows Event Log using the provided parameters. (72 methods) |
| static [LogEntry](net472_EventLogHelper_SmartEventLogger_LogEntry)(…) | Writes a log entry to the specified EventLog with the given parameters. (22 methods) |
| static [MaxSource](net472_EventLogHelper_SmartEventLogger_MaxSource)(…) | Truncates the source name to meet the maximum length allowed by the Windows Event Log system. |
| static [SetRegistryReader](net472_EventLogHelper_SmartEventLogger_SetRegistryReader)(…) | Specifies the [`IRegistryReader`](net472_EventLogHelper.Interfaces_IRegistryReader) implementation to use when accessing the Windows Registry for log-related operations (e.g., determining default event log sources). |
| static [SetWriter](net472_EventLogHelper_SmartEventLogger_SetWriter)(…) | Sets the [`IEventLogWriter`](net472_EventLogHelper.Interfaces_IEventLogWriter) implementation used for logging operations. |
| static [Source](net472_EventLogHelper_SmartEventLogger_Source)(…) | Returns a default event source name. If none is provided, this attempts to determine the calling method's fully qualified name as the source. |

## Remarks

This module abstracts common patterns for writing entries to the Windows Event Log. It simplifies usage by handling:

* Automatic validation and creation of logs and sources.
* Falls back when `log` or `source` parameters are not provided.
* Automatic source naming based on the calling method and class context.
* Safe handling and truncation of long messages to comply with system limits.

The default event log is `Application`. If no source is provided, a fully qualified method name (including namespace and class) is used as the source identifier.

This module is suitable for both production use (via RealEventLogWriter) and unit testing (via a test implementation such as `EventLogHelper.Tests.TestEventLogWriter` in a separate test project).

## See Also

* namespace [EventLogHelper](net472_EventLogHelperNamespace)
* assembly [EventLogHelper](net472_EventLogHelper)
* [SmartEventLogger.cs](https://github.com/dparvin/EventLogHelper/tree/master/Code/EventLogHelper/EventLogHelper/SmartEventLogger.cs)

<!-- DO NOT EDIT: generated by xmldocmd for EventLogHelper.dll -->


