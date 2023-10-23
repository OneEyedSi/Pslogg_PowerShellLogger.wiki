Pslogg uses a simple template to set the format of the messages that are logged:

* Field names are enclosed in curly braces, `{...}`.  These will be replaced by the relevant text when the message is written.  For example, `{MessageLevel}` represents the log level the message is written at.

* All other text in the Message Format template, outside curly braces, is treated as a string literal and will be logged as written.

# Field Names
Valid field names that may appear in a Message Format template are:

| Field Name      | Description                                    |
| --------------- | -----------------------------------------------|
| `{Message}`     | The supplied text message to write to the log. |
| `{Timestamp[:format]}`     | The date and time the log message is recorded. <p>The Timestamp field may include an optional datetime format string, following the field name and separated from it by a colon, ":". <p>Any .NET datetime format string is valid.  For example, `{Timestamp:d}` will format the timestamp using the short date pattern, which is `MM/dd/yyyy` in the US. <p>While the field names in the MessageFormat string are NOT case sensitive the the datetime format string IS case sensitive.  This is because .NET datetime format strings are case sensitive.  For example `d` is the short date pattern while `D` is the long date pattern. <p>The default datetime format string is `yyyy-MM-dd HH:mm:ss.fff`.|
| `{CallerName}`  | The name of the function or script that is writing to the log. <p>If a function is writing to the log the function name will be displayed.  If the log is being written to from a script file, outside any function, the name of the script file will be displayed.  If the log is being written to manually from the Powershell console then `[CONSOLE]` will be displayed. |
| `{CallerLineNumber}` | The line number within the calling script that is writing to the log.  When determining the caller all functions in this module will be ignored; the caller will be the external function or script that calls into this module to write to the log.  If the log is being written to manually from the Powershell console then `[NONE]` will be displayed. |
| `{Category}`    | The Category of the message. |
| `{MessageLevel}` | The Log Level at which the message is being recorded.  For example, the message may be an Error message or a Debug message.  The MessageLevel will always be displayed in upper case. |

# Default Message Format
The default MessageFormat is:

`{Timestamp:yyyy-MM-dd HH:mm:ss.fff} | {CallerName} | {Category} | {MessageLevel} | {Message}`

# Setting the Message Format for the Session
To set the Message Format for the remainder of the current PowerShell session, use `Set-LogConfiguration -MessageFormat`.

## Example
```powershell
Write-LogMessage 'This is a message in the original format' -IsInformation

Set-LogConfiguration -MessageFormat '{Timestamp:yyyy-MM-dd HH:mm:ss},{MessageLevel},{Message}'

Write-LogMessage 'This is a message in the new format' -IsInformation
Write-LogMessage 'This is a second message in the new format' -IsInformation
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/ba75f511-324d-4df4-a0de-3b23b8854357)

# Setting the Message Format for a Single Message
To set the Message Format for a single message, use `Write-LogMessage -MessageFormat`.

## Example
```powershell
Write-LogMessage 'This is a message in the session format' -IsInformation
Write-LogMessage 'This message has its own format' -MessageFormat '***** {Message} *****' -IsInformation
Write-LogMessage 'This is another message in the session format' -IsInformation
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/b336b204-05dc-4d0f-87a4-f592fefbd25d)
