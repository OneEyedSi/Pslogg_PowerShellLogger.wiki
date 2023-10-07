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
    [<CommonParameters>]
```

# Description
Writes a message to either the PowerShell host or to a PowerShell stream, such as the Information stream or the Verbose stream, depending on the logging configuration.  In addition, the message may be written to a log file, once again depending on the logging configuration.

# Notes
The Pslogg logger can be configured via function `Set-LogConfiguration` with settings that persist between messages.  For example, it can be configured to write to the PowerShell host, or to 
PowerShell streams such as the Error stream or the Verbose stream.

## Session Logging Level and Message Level
The most important configuration setting is the `LogLevel`, the session logging level.  This determines which messages will be logged and which will not.  

Possible LogLevels, in order from highest to lowest, are:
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

