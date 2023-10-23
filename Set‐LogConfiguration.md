Sets one or more of the log configuration settings.  

# Syntax
```powershell
Set-LogConfiguration
    -LogConfiguration <Hashtable>
    [<CommonParameters>]
```

```powershell
Set-LogConfiguration
    [-LogLevel <String>]
    [-EnableFileLoggingFromScript]
    [-DisableFileLoggingFromScript]
    [-EnableFileLoggingFromHost]
    [-DisableFileLoggingFromHost]
    [-LogFileName <String>]
    [-IncludeDateInFileName]
    [-ExcludeDateFromFileName]
    [-OverwriteLogFile]
    [-AppendToLogFile]
    [-WriteToHost]
    [-WriteToStreams]
    [-MessageFormat <String>]
    [-CategoryInfoItem <Object>]
    [-CategoryInfoKeyToRemove <Object>]
    [-VerboseTextColor <String>]
    [-DebugTextColor <String>]
    [-InformationTextColor <String>]
    [-WarningTextColor <String>]
    [-ErrorTextColor <String>]
    [<CommonParameters>]
```

```powershell
Set-LogConfiguration
    [-LogLevel <String>]
    [-EnableFileLoggingFromScript]
    [-DisableFileLoggingFromScript]
    [-EnableFileLoggingFromHost]
    [-DisableFileLoggingFromHost]
    [-LogFileName <String>]
    [-IncludeDateInFileName]
    [-ExcludeDateFromFileName]
    [-OverwriteLogFile]
    [-AppendToLogFile]
    [-WriteToHost]
    [-WriteToStreams]
    [-MessageFormat <String>]
    [-CategoryInfoItem <Object>]
    [-CategoryInfoKeyToRemove <Object>]
    [-HostTextColorConfiguration <Hashtable>]
    [<CommonParameters>]
```

# Description
Sets one or more of the log configuration settings.  You can use `Set-LogConfiguration` to set the configuration in one of two ways:

1. By retrieving a copy of the configuration hashtable via `Get-LogConfiguration`, editing the configuration hashtable, then passing the edited hashtable into `Set-LogConfiguration -LogConfiguration`;

2. By using different `Set-LogConfiguration` parameters to update individual configuration settings.

# Notes
If you mess up the configuration you can recover by calling [[Reset‐LogConfiguration]] to reset the configuration back to its default settings.

# Parameters

## -LogConfiguration
A hashtable representing all configuration settings.  For the hashtable format see the help topic for [[Get‐LogConfiguration]].

## -LogLevel
A string that specifies the logging level for the remainder of the current PowerShell session.  It determines whether a message will be logged or not.  

Possible values, in order from highest to lowest, are: \
    VERBOSE \
    DEBUG \
    INFORMATION \
    WARNING \
    ERROR \
    OFF

Only messages with a `MessageLevel` the same as or lower than the `LogLevel` will be logged.

For example, if the `LogLevel` is INFORMATION then only messages with a `MessageLevel` of INFORMATION, WARNING or ERROR will be logged.  Messages with a `MessageLevel` of DEBUG or VERBOSE will not be logged, as those levels are higher than INFORMATION.

## -CategoryInfoItem
Sets one or more items in the `CategoryInfo` hashtable. 

`-CategoryInfoItem` can take two different arguments:

1. A hashtable, of the form:
```powershell
@{
    <category_name_1> = @{ <property1>=<value1>; <property2>=<value2>; ...n }
    <category_name_2> = @{ <property1>=<value1>; <property2>=<value2>; ...n }
    ... 
}
```

If a category name already exists in the `CategoryInfo` hashtable its properties will be updated. If the category name does not exist it will be created.  

Only the two supported property names are allowed:

* `IsDefault`: Indicates the category that will be used as the default, if no `-Category` is specified in `Write-LogMesssage`;

* `Color`: The text color for messages of the specified category, when they are written to the PowerShell console.

2. A two-element array, of the form:
```powershell
<category_name>, @{ <property1>=<value1>; <property2>=<value2>; ...n }
```

This sets a single category.  If the category name already exists its properties will be updated.  If the category name does not already exist it will be created.

Only one category can have the `IsDefault` property set.  If one of the supplied categories has `IsDefault` set then the `IsDefault` property will be removed from all existing categories.  If multiple supplied categories have `IsDefault` set then only the last one processed will end up with `IsDefault`.  The last category processed will depend on the sort order of the `CategoryInfo` hashtable `Keys` collection.

## -CategoryInfoKeyToRemove
Removes one or more categories from the CategoryInfo hashtable.

`-CategoryInfoKeyToRemove` can take two different arguments:

1. An array of category names (`CategoryInfo` hashtable keys);

2. A single category name.

## -HostTextColorConfiguration
A hashtable specifying the different text colors that will be used for different log levels, for log messages written to the PowerShell console.  

The hashtable must have the following keys:

`Verbose`: The text color for messages of log level VERBOSE.  The default value is 'White';

`Debug`: The text color for messages of log level DEBUG.  The default value is 'White';

`Information`: The text color for messages of log level INFORMATION.  The default value is 'White';

`Warning`: The text color for messages of log level WARNING.  The default value is 'Yellow';

`Error`: The text color for messages of log level ERROR.  The default value is 'Red'.  

Possible values for text colors are: 'Black', 'DarkBlue', 'DarkGreen', 'DarkCyan', 'DarkRed', 'DarkMagenta', 'DarkYellow', 'Gray', 'DarkGray', 'Blue', 'Green', 'Cyan', 'Red', 'Magenta', 'Yellow', 'White'.

These colors are only used if `WriteToHost` is set.  If `WriteToStreams` is set these colors are ignored.

## -VerboseTextColor
The text color for messages written to the host at message level VERBOSE.  

This is only used if `WriteToHost` is set.  If `WriteToStreams` is set this color is ignored.

Acceptable values are: 'Black', 'DarkBlue', 'DarkGreen', 'DarkCyan', 'DarkRed', 'DarkMagenta', 'DarkYellow', 'Gray', 'DarkGray', 'Blue', 'Green', 'Cyan', 'Red', 'Magenta', 'Yellow', 'White'.

## -DebugTextColor
The text color for messages written to the host at message level DEBUG.  

This is only used if `WriteToHost` is set.  If `WriteToStreams` is set this color is ignored.

Acceptable values are as per VerboseTextColor.

## -InformationTextColor
The text color for messages written to the host at message level INFORMATION.  

This is only used if `WriteToHost` is set.  If `WriteToStreams` is set this color is ignored.

Acceptable values are as per VerboseTextColor.

## -WarningTextColor
The text color for messages written to the host at message level WARNING.  

This is only used if `WriteToHost` is set.  If `WriteToStreams` is set this color is ignored.

Acceptable values are as per VerboseTextColor.

## -ErrorTextColor
The text color for messages written to the host at message level ERROR.  

This is only used if `WriteToHost` is set.  If `WriteToStreams` is set this color is ignored.

Acceptable values are as per VerboseTextColor.

## -EnableFileLoggingFromScript
A switch parameter that, if set, enables logging to a file from a script or module.

`EnableFileLoggingFromScript` and `DisableFileLoggingFromScript` cannot both be set at the same time.

## -DisableFileLoggingFromScript
A switch parameter that, if set, disables logging to a file from a script or module.

`EnableFileLoggingFromScript` and `DisableFileLoggingFromScript` cannot both be set at the same time.

## -EnableFileLoggingFromHost
A switch parameter that, if set, enables logging to a file from the PowerShell host.

`EnableFileLoggingFromHost` and `DisableFileLoggingFromHost` cannot both be set at the same time.

## -DisableFileLoggingFromHost
A switch parameter that, if set, disables logging to a file from the PowerShell host.

`EnableFileLoggingFromHost` and `DisableFileLoggingFromHost` cannot both be set at the same time.

## -LogFileName
The path to the log file.  

If `LogFile.Name` is `$Null`, empty or blank then messages will not be written to a log file.  They will still be written to either the PowerShell host or PowerShell streams, depending on the value of configuration setting `WriteToHost`.
                
If `LogFile.Name` is specified without a path, or with a relative path, it will be relative to the directory of the calling script, not the Pslogg module.  When called from the PowerShell host, relative paths will be relative to the working directory set in the host.  The default value for `LogFile.Name` is `Results.log`.

## -IncludeDateInFileName
A switch parameter that, if set, will include a date in the log file name.  The date will take the form `_yyyyMMdd` appended to the end of the file name.  For example, `Results_20171129.log`.  

`IncludeDateInFileName` and `ExcludeDateFromFileName` cannot both be set at the same time.

## -ExcludeDateFromFileName
A switch parameter that is the opposite of `IncludeDateInFileName`.  If set it will exclude the date from the log file name.  For example, `Results.log`.  

`IncludeDateInFileName` and `ExcludeDateFromFileName` cannot both be set at the same time.

## -OverwriteLogFile
A switch parameter that, if set, will overwrite any existing log file with the same name as `LogFile.Name`, including the date if `LogFile.IncludeDateInFileName` is set.  The log file will only be overwritten by the first message logged in a given session.  Subsequent messages written in the same session will be appended to the end of the log file.

`OverwriteLogFile` and `AppendToLogFile` cannot both be set at the same time.

## -AppendToLogFile
A switch parameter that is the opposite of `OverwriteLogFile`.  If set new log messages will be appended to the end of an existing log file, if it has the same name as `LogFile.Name`, including the date if `LogFile.IncludeDateInFileName` is set.   

`OverwriteLogFile` and `AppendToLogFile` cannot both be set at the same time.

## -WriteToHost
A switch parameter that, if set, will direct all output to the host, as opposed to one of the PowerShell streams such as `Error` or `Warning`.  Output may also be written to a log file, depending on the `LogFile` configuration settings.

`WriteToHost` and `WriteToStreams` cannot both be set at the same time.

## -WriteToStreams
A switch parameter that complements `WriteToHost`.  If set all output will be directed to PowerShell streams, such as `Error` or `Warning`, rather than to the PowerShell host.  Output may also be written to a log file, depending on the `LogFile` configuration settings.

`WriteToHost` and `WriteToStreams` cannot both be set at the same time.

## -MessageFormat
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

`{Category}`: The Category of the message.

`{MessageLevel}`: The logging level at which the message is being recorded.  For example, the message may be an ERROR message or a DEBUG message.  The MessageLevel will always be displayed in upper case.

# Examples

## Example 1: Use parameter -LogConfiguration to update the entire configuration at once

```powershell
$hostTextColor = @{
                        Error = 'DarkRed'
                        Warning = 'DarkYellow'
                        Information = 'DarkCyan'
                        Debug = 'Gray'
                        Verbose = 'White'
                    }

$logConfiguration = @{   
                        LogLevel = 'DEBUG'
                        MessageFormat = '{CallerName} | {Category} | {Message}'
                        WriteToHost = $True
                        HostTextColor = $hostTextColor
                        LogFile = @{
                                        WriteFromScript = $False
                                        WriteFromHost = $True
                                        Name = 'Debug.log'
                                        IncludeDateInFileName = $False
                                        Overwrite = $False
                                    }
                        CategoryInfo = @{}
                    }
                    
Set-LogConfiguration -LogConfiguration $logConfiguration
```

## Example 2: Use Get-LogConfiguration and Set-LogConfiguration to update the configuration

```powershell
$config = Get-LogConfiguration
$config.LogLevel = 'ERROR'
$config.LogFile.Name = 'Error.log'
$config.CategoryInfo['FileCopy'] = @{Color = 'DarkYellow'}
Set-LogConfiguration -LogConfiguration $config
```

## Example 3: Set the details of the log file using individual parameters

```powershell
Set-LogConfiguration -LogFileName 'Debug.log' -ExcludeDateFromFileName `
    -AppendToLogFile -EnableFileLoggingFromHost
```

## Example 4: Set the LogLevel and MessageFormat using individual parameters

```powershell
Set-LogConfiguration -LogLevel Warning `
    -MessageFormat '{Timestamp:yyyy-MM-dd HH:mm:ss},{Category},{Message}'
```

## Example 5: Add a single CategoryInfo item using the tuple (two-element array) syntax

```powershell
Set-LogConfiguration -CategoryInfoItem FileCopy, @{ Color = 'Blue' }
```

## Example 6: Change the default Category using the tuple (two-element array) syntax

```powershell
Set-LogConfiguration -CategoryInfoItem FileCopy, @{ IsDefault = $True }
```

## Example 7: Add multiple CategoryInfo items using the hashtable syntax

```powershell
Set-LogConfiguration -CategoryInfoItem @{ 
                                        FileCopy = @{ Color = 'Blue' } 
                                        FileAdd = @{ Color = 'Yellow' } 
                                        }
```

If the configuration `CategoryInfo` hashtable already includes keys `FileCopy` and `FileAdd` the colors of those `CategoryInfo` items will be updated.  If the keys do not already exist they will be created.

## Example 8: Remove a single CategoryInfo item

```powershell
Set-LogConfiguration -CategoryInfoKeyToRemove PartialFailure
```

The `CategoryInfo` item with key `PartialFailure` will be removed, if it exists.  No error is thrown if the key does not exist.

## Example 9: Remove multiple CategoryInfo items

```powershell
Set-LogConfiguration -CategoryInfoKeyToRemove Progress,PartialFailure
```

The `CategoryInfo` items with keys `Progress` and `PartialFailure` will be removed, if they exist.

## Example 10: Set the text colors used by the host to display error and warning messages

```powershell
Set-LogConfiguration -ErrorTextColor DarkRed -WarningTextColor DarkYellow
```

## Example 11: Set all text colors simultaneously

```powershell
$hostColors = @{
                    Error = 'DarkRed'
                    Warning = 'DarkYellow'
                    Information = 'DarkCyan'
                    Debug = 'Cyan'
                    Verbose = 'Gray'
                }
                
Set-LogConfiguration -HostTextColorConfiguration $hostColors
```
    
# Related Links
[[Write‐LogMessage]]

[[Get‐LogConfiguration]]

[[Reset‐LogConfiguration]]