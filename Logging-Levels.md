# Pslogg Logging Levels

Pslogg supports six logging levels.  In order from highest level to lowest they are:

* VERBOSE
* DEBUG
* INFORMATION
* WARNING
* ERROR
* OFF

# Logging Level Functionality

In Pslogg logging levels support the following functionality:

1. When `-WriteToHost` is set, highlighting different types of messages in different colors.  
For example, by default, messages at the ERROR level are written to the host in red:

```powershell
write-logmessage "Everything's fine" -isinformation
write-logmessage "Oh no, it's all gone wrong!" -iserror
write-logmessage "Back to normal" -isinformation
```
produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/e9e04128-7b29-4586-88e1-c043ea636e7c)

2. When `-WriteToStreams` is set, the message level determines which PowerShell stream the message is written to.  
For example, a message at the VERBOSE level will be written to the verbose stream, while a message at the WARNING level will be written to the warning stream.  Each log level, apart from OFF, has a corresponding PowerShell stream.

3. When writing to a log file is enabled, the message level can be used to filter the log file to find certain types of messages.  By default the `{MessageLevel}` field is included in log messages by default, to support such filtering.

4. The session logging level can be used to suppress or display messages of different logging levels.  See Suppressing and Displaying Messages using Session Logging Level, below.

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
These commands would output the following text to the host:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/40d221b9-bc6a-4392-8ad3-4ef7db4e414b)

## The -MessageLevel Parameter
The `-MessageLevel` supports setting the logging level of a message programmatically.  For example, it allows your script to set the logging level of a message depending on the outcome of some process.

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



