Gets a copy of the log configuration settings.

# Syntax
```powershell
Get-LogConfiguration
    [<CommonParameters>]
```

# Description
Gets a copy of the log configuration settings, not a reference to the live configuration.  

# Outputs
A hashtable with the following keys:

## LogLevel
The session logging level.  It determines whether a message will be logged or not.  

Possible values, in order from highest to lowest, are: \
    VERBOSE \
    DEBUG \
    INFORMATION \
    WARNING \
    ERROR \
    OFF

Only messages with a `MessageLevel` the same as or lower than the `LogLevel` will be logged.

For example, if the `LogLevel` is INFORMATION then only messages with a `MessageLevel` of INFORMATION, WARNING or ERROR will be logged.  Messages with a `MessageLevel` of DEBUG or VERBOSE will not be logged, as those levels are higher than INFORMATION.

## LogFile
Properties of the log file that messages can optionally be written to.
        
Specified via a hashtable with the following keys:

### WriteFromScript 
If `$True` then log messages will be written to a log file when `Write-LogMessage` is called from a script or a module.  The default value is `$True`.

### WriteFromHost 
If `$True` then log messages will be written to a log file when `Write-LogMessage` is called from the PowerShell host.  The default value is `$False`.

### Name
The name of the log file.  If `LogFile.Name` is `$Null`, empty or blank then messages will not be written to a log file.  
	
If `LogFile.Name` is specified without a path, or with a relative path, it will be relative to the directory of the calling script, not the Pslogg module.  If a log message is written from the PowerShell console, rather than from a script, then `LogFile.Name` will be relative to the working directory set in the PowerShell console.

The `LogFile.Name` is the raw file name before the path is resolved, and before any date is appended.

The default value for Log.FileName is `Results.log`.  

### IncludeDateInFileName
If `$True` then the log file name will have a date, of the form `_yyyyMMdd` appended to the end of the file name.  For example, `Results_20171129.log`.  The default value is `$True`.

### Overwrite
If `$True` any existing log file with the same name as `LogFile.Name`, including the date if `LogFile.IncludeDateInFileName` is set, will be overwritten.  The log file will only be overwritten by the first message logged in a given session.  Subsequent messages written in the same session will be appended to the end of the log file.  

If `$False` new log messages will be appended to the end of the existing log file.  

If no file exists with the same name as `LogFile.Name` it will be created, regardless of the value of `LogFile.Overwrite`.  

The default value is `$True`.

### FullPathReadOnly
The fully resolved path to the current log file.  This will include the date if `LogFile.IncludeDateInFileName` is set.  It will also be the full absolute path to the log file, rather than a relative path.  
	
Any date included in the file name may not necessarily be today's date; the file name returned is simply the name of the file Pslogg is currently configured to write to, whatever that name may be.

While it is possible to set the value of `LogFile.FullPathReadOnly` without error, any value it is set to will be ignored.  Its value will be recalculated based on the values of the other LogFile settings, and whether the log message is being written from a script or module, or whether it is being written from the PowerShell host.

## WriteToHost
If `$True` then log messages will be written to the PowerShell host.  

If `$False` then log messages will be written to the appropriate PowerShell stream.  For example, Error messages will be written to the error stream, Warning messages will be written to the warning stream, etc. 

The default value is `$True`.
		
## MessageFormat
A string that sets the format of log messages.  

Text enclosed in curly braces, `{...}`, represents the name of a field which will be included in the logged message.  The field names are not case sensitive.   

Text enclosed in curly braces that doesn't match a field name will be treated as a string literal and will appear in the logged message exactly as specified.  
        
Any other text will be treated as a string literal and will appear in the logged message exactly as specified.
        
Leading spaces in the `MessageFormat` string will be retained when the message is written to the logs to allow log messages to be indented.  Trailing spaces in the `MessageFormat` string will not be included in the logged messages.
		
Possible field names are:

`{Message}`: The supplied text message to write to the log;

`{Timestamp}`: The date and time the log message is recorded.  The Timestamp field may include an optional datetime format string, following the field name and separated from it by a colon, ":".  Any .NET datetime format string is valid.  For example, `{Timestamp:d}` will format the timestamp using the short date pattern, which is `MM/dd/yyyy` in the US.  While the field names in the MessageFormat string are NOT case sensitive the datetime format string IS case sensitive.  This is because .NET datetime format strings are case sensitive.  For example `d` is the short date pattern while `D` is the long date pattern.  The default datetime format string is `yyyy-MM-dd HH:mm:ss.fff`.

`{CallerName}`: The name of the function or script that is writing to the log.  When determining the caller name all functions in this module will be ignored; the caller name will be the external function or script that calls into this module to write to the log.  If a function is writing to the log the function name will be displayed.  If the log is being written to from a script file, outside any function, the name of the script file will be displayed.  If the log is being written to manually from the PowerShell console then `[CONSOLE]` will be displayed.

`{CallerLineNumber}`: The line number within the calling script that is writing to the log.  When determining the caller all functions in this module will be ignored; the caller will be the external function or script that calls into this module to write to the log.  If the log is being written to manually from the Powershell console then `[NONE]` will be displayed.

`{Category}`: The Category of the message.  It will always be displayed in upper case.

`{MessageLevel}`: The logging level at which the message is being recorded.  For example, the message may be an ERROR message or a DEBUG message.  The MessageLevel will always be displayed in upper case.
			
The default MessageFormat is: 

`{Timestamp:yyyy-MM-dd HH:mm:ss.fff} | {CallerName} | {Category} | {MessageLevel} | {Message}`.

## HostTextColor
A hashtable that specifies the different text colors that will be used for different log levels, for log messages written to the PowerShell console.  `HostTextColor` only applies if `WriteToHost` is `$True`.  
        
The hashtable has the following keys:

`Verbose`: The text color for messages of log level VERBOSE.  The default value is 'White';

`Debug`: The text color for messages of log level DEBUG.  The default value is 'White';

`Information`: The text color for messages of log level INFORMATION.  The default value is 'White';

`Warning`: The text color for messages of log level WARNING.  The default value is 'Yellow';

`Error`: The text color for messages of log level ERROR.  The default value is 'Red'.  

Possible values for text colors are: 'Black', 'DarkBlue', 'DarkGreen', 'DarkCyan', 'DarkRed', 'DarkMagenta', 'DarkYellow', 'Gray', 'DarkGray', 'Blue', 'Green', 'Cyan', 'Red', 'Magenta', 'Yellow', 'White'.

## CategoryInfo
A hashtable that defines Categories and their properties.  It takes the form:
```powershell
@{
    <category_name_1> = @{ <property1>=<value1>; <property2>=<value2>; ...n }
    <category_name_2> = @{ <property1>=<value1>; <property2>=<value2>; ...n }
    ... 
}
``` 
       
Two properties are supported:

* `IsDefault`: Indicates the category that will be used as the default, if no `-Category` is specified in `Write-LogMesssage`;

* `Color`: The text color for messages of the specified category, when they are written to the PowerShell console.

# Notes
`Get-LogConfiguration` returns a copy of the Pslogg configuration, NOT a reference to the live configuration.  This means any changes to the hashtable retrieved by `Get-LogConfiguration` will NOT be reflected in Pslogg's configuration.  The configuration can only be updated via `Set-LogConfiguration`.  This ensures the Pslogg internal state is updated correctly. 

Although changes to the hashtable retrieved by `Get-LogConfiguration` will not be reflected in the Pslogg configuration, the updated hashtable can be written back into the Pslogg configuration via `Set-LogConfiguration -LogConfiguration`. 

# Examples
## Example 1: Get the text color for messages with category Success
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.CategoryInfo.Success.Color 
```

produces the following output:

```powershell
    Green
```

## Example 2: Get the text colors for all message levels
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.HostTextColor 
```

produces the following output:

```powershell
    Name                 Value
    ----                 -----
    Debug                White
    Error                Red
    Warning              Yellow
    Verbose              White
    Information          Cyan
```

## Example 3: Get the text color for messages of level ERROR
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.HostTextColor.Error 
```

produces the following output:

```powershell
    Red
```

## Example 4: Get the name of the file that messages will be logged to
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.LogFile.Name 
```

produces the following output:

```powershell
    Results.log
```

The name returned is the "raw" file name.  It will not include a date, if Pslogg is configured to include dates in log file names.

## Example 5: Get the full path of the file that messages will be logged to
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.LogFile.FullPathReadOnly 
```

produces the following output:

```powershell
    C:\Users\Me\Documents\PowerShell\MyTestScript\Results_20201027.log
```

In contrast to `$config.LogFile.Name`, `$config.LogFile.FullPathReadOnly` is the absolute path to the log file.  It will include the date, if Pslogg is configured to include dates in log file names.  

## Example 6: Get the format of log messages
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.MessageFormat 
```

produces the following output:

```powershell
    {Timestamp:yyyy-MM-dd HH:mm:ss.fff} | {CallerName} | {Category} | {MessageLevel} | {Message}
```

## Example 7: Use Get-LogConfiguration and Set-LogConfiguration to update Pslogg's configuration
```powershell
$config = Get-LogConfiguration
$config.LogLevel = 'ERROR'
$config.LogFile.Name = 'Error.log'
$config.CategoryInfo['FileCopy'] = @{Color = 'DarkYellow'}
Set-LogConfiguration -LogConfiguration $config
```

# Related Links
[[Write‐LogMessage]]

[[Set‐LogConfiguration]]

[[Reset‐LogConfiguration]]