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

4. The session logging level can be used to suppress or display messages of different levels.  See Suppressing and Displaying Messages using Session Logging Level, below.
