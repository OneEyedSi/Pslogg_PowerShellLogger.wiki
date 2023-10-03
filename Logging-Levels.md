# Pslogg Logging Levels

Pslogg supports six logging levels.  In order from highest level to lowest they are:

* VERBOSE
* DEBUG
* INFORMATION
* WARNING
* ERROR
* OFF

# Uses for Logging Levels

In Pslogg logging levels support the following functionality:

1. When `-WriteToHost` is set, messages with different logging levels are written in different colors.  
For example, by default, messages at the ERROR level are written to the PowerShell console in red.  See [Default Colors for Logging Levels](#default-colors-for-logging-levels).

2. When `-WriteToStreams` is set, the message level determines which PowerShell stream the message is written to.  
For example, a message at the VERBOSE level will be written to the verbose stream, while a message at the WARNING level will be written to the warning stream.  Each log level, apart from OFF, has a corresponding PowerShell stream.

3. When writing to a log file is enabled, the message level can be used as filter text to filter the log file to find certain types of messages, for example, ERROR messages.  The `{MessageLevel}` field is included in log messages by default, to support such filtering.

4. The session logging level can be used to suppress or display messages of different logging levels.  See [Displaying and Suppressing Messages using Session Logging Level](#displaying-and-suppressing-messages-using-session-logging-level), below.

# Setting the Logging Level When Writing a Message

Pslogg provides two mechanisms to set the logging level of a message:
1. Logging Level Switches
2. The `-MessageLevel` Parameter

## Logging Level Switches
Pslogg provides different switches to write messages at different logging levels:
* -IsVerbose
* -IsDebug
* -IsInformation
* -IsWarning
* -IsError

In general, it's easier to use the switches than the `-MessageLevel` parameter to set the message logging level, since the switch syntax is more concise.

### Example
```powershell
write-logmessage "This is an information message" -isinformation
write-logmessage "This is an error message" -iserror
```
produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/40d221b9-bc6a-4392-8ad3-4ef7db4e414b)

## The -MessageLevel Parameter
The `Write-LogMessage -MessageLevel` parameter supports setting the logging level of a message programmatically.  For example, it allows your script to set the logging level of a message depending on the outcome of some process.

### Example
```powershell
for($i = 1; $i -le 3; $i++)
{
    $messageLevel = 'INFORMATION'
    if ($i -eq 2) { $messageLevel = 'WARNING' }
    Write-LogMessage "This is message number $i" -MessageLevel $messageLevel
}
```
produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/4ceb7c7d-bc89-4a4d-8ddb-f003f8c801e3)

# Default Colors for Logging Levels
When messages are written to the PowerShell console, each logging level will be written in its own color.  The default colors are:
* VERBOSE: White
* DEBUG: White
* INFORMATION: White
* WARNING: Yellow
* ERROR: Red

## Example
```powershell
Set-LogConfiguration -LogLevel VERBOSE

Write-LogMessage 'This is a verbose message' -IsVerbose
Write-LogMessage 'This is a debug message' -IsDebug
Write-LogMessage 'This is an information message' -IsInformation
Write-LogMessage 'This is a warning message' -IsWarning
Write-LogMessage 'This is an error message' -IsError
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/72d14e64-c7de-4d89-8176-0e8347f2f1bc)

# Displaying and Suppressing Messages using Session Logging Level

Sometimes you may have a situation where you want to display a message under some circumstances, and hide it under different circumstances.  A typical example is adding debugging messages to your script while you develop it, to help diagnose problems.  Once the script is in use, however, you want to hide those debug messages as you're only interested in information and error messages.

Rather than manually removing the debug messages from the script once it reaches production you can simply configure Pslogg to not display messages of a certain logging level.  You configure this by setting the **session logging level** via _**Set-LogConfiguration**_.  _Set-LogConfiguration_ can be called once and Pslogg will remember the configuration settings for the remainder of the current PowerShell session.

Only messages at a level less than or equal to the session logging level are displayed.

The default session logging level is INFORMATION.  That means, by default, only messages at a level of INFORMATION, WARNING or ERROR will be logged. Messages at a level of DEBUG or VERBOSE will not be logged, as these log levels are higher than INFORMATION.

## Example
```powershell
Set-LogConfiguration -LogLevel DEBUG

Write-LogMessage 'This is a debug message' -IsDebug
Write-LogMessage 'This is an information message' -IsInformation
```
produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/10a7422e-d30c-4036-a377-f8364e01cc90)

The following code is almost identical.  The only difference is that the session logging level is set to INFORMATION, not DEBUG:

```powershell
Set-LogConfiguration -LogLevel INFORMATION

Write-LogMessage 'This is a debug message' -IsDebug
Write-LogMessage 'This is an information message' -IsInformation
```

It produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/059982d7-0a89-4362-8f7f-d5361c885c0c)

The debug message is suppressed because the DEBUG logging level is higher than the session logging level, which is set to INFORMATION.

