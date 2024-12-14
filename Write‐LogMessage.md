Writes a message to the PowerShell host or a PowerShell stream and, optionally, to a log file.

# Syntax
```powershell
Write-LogMessage
    [[-Message] <String>] 
    [-HostTextColor <String>] 
    [-MessageFormat <String>] 
    [-MessageLevel <String>] 
    [-Category <String>] 
    [-WriteToHost] 
    [-WriteToStreams]
    [-WriteToFile]
    [-DoNotWriteToFile]
    [<CommonParameters>]
```

```powershell
Write-LogMessage
    [[-Message] <String>] 
    [-HostTextColor <String>] 
    [-MessageFormat <String>] 
    [-IsVerbose]
    [-IsDebug] 
    [-IsInformation] 
    [-IsWarning]
    [-IsError] 
    [-Category <String>] 
    [-WriteToHost] 
    [-WriteToStreams]
    [-WriteToFile]
    [-DoNotWriteToFile]
    [<CommonParameters>]
```

# Description
Writes a message to either the PowerShell host or to a PowerShell stream, such as the Information stream or the Verbose stream, depending on the logging configuration.  In addition, the message may be written to a log file, once again depending on the logging configuration.

# Notes
The Pslogg logger can be configured via function `Set-LogConfiguration` with settings that persist between messages.  For example, it can be configured to write to the PowerShell host, or to 
PowerShell streams such as the Error stream or the Verbose stream.

## Session Logging Level and Message Level
The most important configuration setting is the `LogLevel`, the session logging level.  This determines which messages will be logged and which will not.  

Possible LogLevels, in order from highest to lowest, are: \
    VERBOSE \
    DEBUG \
    INFORMATION \
    WARNING \
    ERROR \
    OFF

Each message to be logged has a Message Level.  This may be set explicitly when calling `Write-LogMessage` or the default value of INFORMATION may be used.  The Message Level is compared to the `LogLevel` in the logger configuration.  Only messages with a Message Level the same as or lower than the configured `LogLevel` will be logged.  

For example, if the `LogLevel` is INFORMATION then only messages with a Message Level of INFORMATION, WARNING or ERROR will be logged.  Messages with a Message Level of DEBUG or VERBOSE will not be logged, as those levels are higher than INFORMATION.

When calling `Write-LogMessage` the Message Level can be set in two different ways:

1. Via parameter -MessageLevel:  The Message Level is specified as text.  For example:

```powershell
Write-LogMessage 'Hello world' -MessageLevel 'VERBOSE'
```

2. Via Message Level switch parameters:  There are switch parameters for each possible Message Level: `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning` and `-IsError`.  For example:

```powershell
Write-LogMessage 'Hello world' -IsVerbose
```

Only one Message Level switch may be set for a given message.  

## Overriding Configuration for a Single Message

Several configuration settings can be overridden for a single log message.  The changes apply only to that one message; subsequent messages will return to using the settings in the logger configuration.  Settings that can be overridden on a per-message basis are:

1. The message destination:  The message can be logged to a different destination from the one specified in the logger configuration by using the switch parameters `-WriteToHost` or `-WriteToStreams`;

2. The host text color:  If the message is being written to the PowerShell host, as opposed to PowerShell streams, its text color can be set via parameter `-HostTextColor`.  Any valid PowerShell console color can be used;

3. The message format:  The format of the message can be set via parameter `-MessageFormat`.

# Parameters

## -Message
The message to be logged. 

## -HostTextColor
The ForegroundColor the message will be written in, if the message is written to the PowerShell console.

If the message is written to a PowerShell stream, such as the Information stream, this color is ignored.

Acceptable values are: 'Black', 'DarkBlue', 'DarkGreen', 'DarkCyan', 'DarkRed', 'DarkMagenta', 'DarkYellow', 'Gray', 'DarkGray', 'Blue', 'Green', 'Cyan', 'Red', 'Magenta', 'Yellow', 'White'.

## -MessageFormat: 
A string that sets the format of the text that will be logged.  If `-MessageFormat` is not specified explicitly when calling `Write-LogMessage` the `MessageFormat` from the logger configuration will be used.

Text enclosed in curly braces, `{...}`, represents the name of a field which will be included in the logged text.  The field names are not case sensitive.   

Text enclosed in curly braces that doesn't match a field name will be treated as a string literal and will appear in the logged message exactly as specified.  
        
Any other text will be treated as a string literal and will appear in the logged text exactly as specified.    
        
Leading spaces in the `MessageFormat` string will be retained when the text is written to the log to allow log messages to be indented.  Trailing spaces in the `MessageFormat` string will be removed, and will not be written to the log.
		
Possible field names are:

`{Message}`: The supplied text message to write to the log;

`{Timestamp[:format]}`: The date and time the log message is recorded.  The Timestamp field may include an optional datetime format string inside the curly braces, following the field name and separated from it by a colon, ":".  Any .NET datetime format string is valid.  For example, `{Timestamp:d}` will format the timestamp using the short date pattern, which is `MM/dd/yyyy` in the US.  While the field names in the MessageFormat string are NOT case sensitive the datetime format string IS case sensitive.  This is because .NET datetime format strings are case sensitive.  For example `d` is the short date pattern while `D` is the long date pattern.  The Timestamp field may be specified without any datetime format string.  For example, `{Timestamp}`.  In that case the default datetime format string, `yyyy-MM-dd HH:mm:ss.fff`, will be used.

`{CallerName}`: The name of the function or script that is writing to the log.  When determining the caller name all functions in the Pslogg module will be ignored; the caller name will be the external function or script that calls the Pslogg module to write to the log.  If a function is writing to the log the function name will be displayed.  If the log is being written to from a script file, outside any function, the name of the script file will be displayed.  If the log is being written to manually from the PowerShell console then `[CONSOLE]` will be displayed.

`{CallerLineNumber}`: The line number within the calling script that is writing to the log.  When determining the caller all functions in this module will be ignored; the caller will be the external function or script that calls into this module to write to the log.  If the log is being written to manually from the Powershell console then `[NONE]` will be displayed.

`{Category}`: The Category of the message.  If no Message Category is explicitly specified when calling `Write-LogMessage` the default Category from the logger configuration will be used.  The Category will always be displayed in upper case.

`{MessageLevel}`: The Message Level at which the message is being recorded.  For example, the message may be an ERROR message or a DEBUG message.  The MessageLevel will always be displayed in upper case.
			
## -MessageLevel
A string that specifies the Message Level of the message.  Possible values are the LogLevels: \
    VERBOSE \
    DEBUG \
    INFORMATION \
    WARNING \
    ERROR

The Message Level is compared to the `LogLevel` in the logger configuration.  If the Message Level is the same as or lower than the `LogLevel` the message will be logged.  If the Message Level is higher than the `LogLevel` the message will not be logged.

For example, if the `LogLevel` is INFORMATION then only messages with a Message Level of INFORMATION, WARNING or ERROR will be logged.  Messages with a Message Level of DEBUG or VERBOSE will not be logged, as those levels are higher than INFORMATION.

`-MessageLevel` cannot be specified at the same time as one of the Message Level switch parameters: `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning` and `-IsError`.  Either `-MessageLevel` can be specified or one or the Message Level switches can be specified but not both.

In addition to determining whether the message will be logged or not, `-MessageLevel` has the following effects:

1. If the message is set to be written to a PowerShell stream it determines which stream the message will be written to: The Verbose stream, the Debug stream, the Information stream, the Warning stream or the Error stream;

2. If the message is set to be written to the host and the `-HostTextColor` parameter is not specified `-MessageLevel` determines the ForegroundColor the message will be written in.  The appropriate color is read from the logger configuration `HostTextColor` hash table.  For example, if the `-MessageLevel` is ERROR the text ForegroundColor will be set to the color specified by logger configuration `HostTextColor.Error`;

3. The `{MessageLevel}` placeholder in the `MessageFormat` string, if present, will be replaced by the `-MessageLevel` text.  For example, if `-MessageLevel` is ERROR the `{MessageLevel}` placeholder will be replaced by the text `ERROR`.

Using the Message Level switches, for example `-IsDebug`, to set the Message Level is more concise than using `-MessageLevel` and specifying the Message Level via text.  However, `-MessageLevel` is useful for setting the  Message Level programmatically, based on the outcome of some process.

## -IsVerbose
Sets the Message Level to VERBOSE.

`-IsVerbose` is one of the Message Level switch parameters.  Only one Message Level switch may be set at the same time.  The Message Level switch parameters are: \
    `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning`, `-IsError`.
	
## -IsDebug
Sets the Message Level to DEBUG.

`-IsDebug` is one of the Message Level switch parameters.  Only one Message Level switch may be set at the same time.  The Message Level switch parameters are: \
    `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning`, `-IsError`.
	
## -IsInformation
Sets the Message Level to INFORMATION.

`-IsInformation` is one of the Message Level switch parameters.  Only one Message Level switch may be set at the same time.  The Message Level switch parameters are: \
    `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning`, `-IsError`.

## -IsWarning
Sets the Message Level to WARNING.

`-IsWarning` is one of the Message Level switch parameters.  Only one Message Level switch may be set at the same time.  The Message Level switch parameters are: \
    `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning`, `-IsError`.

## -IsError
Sets the Message Level to ERROR.  

`-IsError` is one of the Message Level switch parameters.  Only one Message Level switch may be set at the same time.  The Message Level switch parameters are: \
    `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning`, `-IsError`.

## -Category
A string that specifies the Message Category of the message.  Any string can be specified.  

The Message Category can have a color specified in the configuration `CategoryInfo` hash table.  If the `-HostTextColor` parameter is not specified and the message is being written to the PowerShell console, the ForegroundColor will be set to the `CategoryInfo` color from the configuration.

For example, if the `-Category` is 'Success' the text ForegroundColor will be set to the logger configuration `CategoryInfo.Success.Color`.

`-Category` will default to the configuration `CategoryInfo` name which has `IsDefault` set.

## -WriteToHost
A switch parameter that, if set, will write the message to the PowerShell host (usually the PowerShell console), as opposed to one of the PowerShell streams such as Error or Warning.

`-WriteToHost` overrides the logger configuration setting `WriteToHost`.

`-WriteToHost` and `-WriteToStreams` cannot both be set at the same time.

## -WriteToStreams
A switch parameter that complements `-WriteToHost`.  If set the message will be written to a PowerShell stream.  

`-WriteToStreams` overrides the logger configuration setting `WriteToHost`.

Which PowerShell stream is written to is determined by the Message Level, which may be set via the `-MessageLevel` parameter or by one of the Message Level switch parameters: `-IsVerbose`, `-IsDebug`, `-IsInformation`, `-IsWarning` or `-IsError`.

`-WriteToHost` and `-WriteToStreams` cannot both be set at the same time.`

## -WriteToFile
A switch parameter that, if set, will write the message to a log file.  The log file written to depends on the `LogFile` configuration settings.

`-WriteToFile` overrides the logger configuration settings `LogFile.WriteFromScript` or `LogFile.WriteFromHost`, depending on whether `Write-LogMessage` is called from a script or module, or from the PowerShell host.

`-WriteToFile` and `-DoNotWriteToFile` cannot both be set at the same time.

## -DoNotWriteToFile
A switch parameter that, if set, will prevent the message being written to a log file.

`-DoNotWriteToFile` overrides the logger configuration settings `LogFile.WriteFromScript` or `LogFile.WriteFromHost`, depending on whether `Write-LogMessage` is called from a script or module, or from the PowerShell host.

`-WriteToFile` and `-DoNotWriteToFile` cannot both be set at the same time.

# Examples

## Example 1: Write error message to the log
```powershell
try
{
    ...
}
catch [System.IO.FileNotFoundException]
{
    Write-LogMessage -Message "Error while updating file: $($_.Exception.Message)" -IsError
}
```

## Example 2: Write debug message to the log
```powershell
Write-LogMessage "Updating user settings for $userName..." -IsDebug
```

The `-Message` parameter is optional.

## Example 3: Write to the log, specifying the MessageLevel rather than using a Message Level switch
```powershell
Write-LogMessage "Updating user settings for $userName..." -MessageLevel 'DEBUG'
```

## Example 4: Write message to the log with a certain category
```powershell
Write-LogMessage 'File copy completed successfully.' -Category 'Success' -IsInformation
```

## Example 5: Write message to the PowerShell host in a specified color
```powershell
Write-LogMessage 'Updating user settings...' -WriteToHost -HostTextColor Cyan
```

The `MessageLevel` wasn't specified so it will default to INFORMATION.

## Example 6: Write message to the Debug PowerShell stream, rather than to the host
```powershell
Write-LogMessage 'Updating user settings...' -WriteToStreams -IsDebug
```

## Example 7: Write message to both the PowerShell host and a log file:
The name of the log file is specified via the `LogFile` configuration settings.
```powershell
Write-LogMessage 'Updating user settings...' -WriteToHost -WriteToFile
```

## Example 8: Write message with a custom message format which only applies to this one message
```powershell
Write-LogMessage "***** Running on server: $serverName *****" -MessageFormat '{message}'
```

The message written to the log will only include the specified message text.  It will not include other fields, such as `{Timestamp}` or `{CallerName}`.

# Related Links
[[Get‐LogConfiguration]]

[[Set‐LogConfiguration]]

[[Reset‐LogConfiguration]]

[[Categories]]

[[Configuration]]

[[Logging Levels]]

[[Message Format]]

[[Writing to a Log File]]