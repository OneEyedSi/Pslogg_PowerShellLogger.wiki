Pslogg exports three configuration-related functions:

1. `Get-LogConfiguration`: Retrieves a copy of the current configuration settings in the form of a hashtable;

2. `Set-LogConfiguration`: Sets one or more configuration settings. Use this function to set up the Pslogg module prior to writing any log messages;

3. `Reset-LogConfiguration`: Resets the configuration back to its default settings.

Pslogg is designed so you only have to set the configuration once per PowerShell session.  For the remainder of the PowerShell session Pslogg will remember the configuration you set.

# Configuration Settings Format
Pslogg stores its configuration settings in a hashtable, in the form:

```powershell
@{
    <configuration_setting_1>=<value_1>
    <configuration_setting_2>=<value_2>
    ...
}
```

# List of Configuration Settings
| Setting Name | Description | Value |
| ------------ | ----------- | ----- |
| `LogLevel` | <p>Session logging level.</p><p>See [[Displaying and Suppressing Messages using Session Logging Level\|Logging Levels#displaying-and-suppressing-messages-using-session-logging-level]]</p> | string. One of: VERBOSE, DEBUG, INFORMATION, WARNING, ERROR, OFF. |
| `CategoryInfo` | <p>Category definitions and properties.</p><p>See [[Categories]].</p> | hashtable of category names and their properties. |
| `HostTextColor` | <p>The text color to display messages of each `LogLevel` in, when writing log messages to the PowerShell console.</p><p>See [[Default Colors for Logging Levels\|Logging Levels#default-colors-for-logging-levels]] for the default host text colors.</p> | hashtable of log levels and their corresponding colors. |
| `LogFile` | Properties of the log file that messages can optionally be written to. | hashtable |
| `WriteToHost` | <p>When `$true`, log messages are written to the PowerShell host, usually the PowerShell console.</p><p>When `$false`, log messages are written to PowerShell streams.<p> | boolean. One of: `$true`, `$false` |
| `MessageFormat` | <p>A template specifying the format of the log messages that Pslogg will write.</p><p>See [[Message Format]].</p> | string |

# Viewing the Current Configuration
`Get-LogConfiguration` returns a _copy_ of the current configuration, not a _reference_ to it.  This is by design.  Updating the values in the hashtable returned by `Get-LogConfiguration` will have no effect on the Pslogg configuration.  The configuration can only be updated via `Set-LogConfiguration`, see below.  Doing updates this way ensures the Pslogg internal state is updated correctly.

## Examples
```powershell
Reset-LogConfiguration
Get-LogConfiguration
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/5c321115-d355-402d-891c-7357973dd1a4)

To view details of a nested hashtable:
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.CategoryInfo
```

produces the following outout:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/34244ae1-a28a-4947-8072-d3e50058ac4b)

# Setting the Configuration
Use `Set-LogConfiguration` to configure Pslogg. This can be done in one of two ways:

1. By using different parameters to update individual configuration settings;
2. By editing the configuration hashtable.

## Using Parameters to Update Individual Settings
| Parameter | Configuration Setting | Notes |
| --------- | --------------------- | ----- |
| `-LogLevel` | `LogLevel` | See [[Displaying and Suppressing Messages using Session Logging Level\|Logging Levels#displaying-and-suppressing-messages-using-session-logging-level]] |
| `-HostTextColorConfiguration`| `HostTextColor` | <p>Takes a hashtable specifying the text color for each logging level, for log messages written to the PowerShell console.</p><p>The hashtable must have the following keys:</p><p>**Verbose**: The text color for messages of log level Verbose.  The default value is 'White'.</p><p>**Debug**: The text color for messages of log level Debug.  The default value is 'White';</p><p>**Information**: The text color for messages of log level Information.  The default value is 'White';</p><p>**Warning**: The text color for messages of log level Warning.  The default value is 'Yellow';</p><p>**Error**: The text color for messages of log level Error.  The default value is 'Red';</p><p>Possible values for text colors are: 'Black', 'DarkBlue', 'DarkGreen', 'DarkCyan', 'DarkRed', 'DarkMagenta', 'DarkYellow', 'Gray', 'DarkGray', 'Blue', 'Green', 'Cyan', 'Red', 'Magenta', 'Yellow', 'White'.</p><p>These settings only take effect when `WriteToHost` is `$true`.  When it is `$false` these settings are ignored.</p> |
| `-VerboseTextColor` | `HostTextColor.Verbose` | <p>The text color for the VERBOSE logging level, for log messages written to the PowerShell console.</p><p>The default color is 'White'.</p><p>This setting only takes effect when `WriteToHost` is `$true`.  When it is `$false` this setting is ignored.</p> |
| `-DebugTextColor` | `HostTextColor.Debug` | <p>The text color for the DEBUG logging level, for log messages written to the PowerShell console.</p><p>The default color is 'White'.</p><p>This setting only takes effect when `WriteToHost` is `$true`.  When it is `$false` this setting is ignored.</p> |
| `-InformationTextColor` | `HostTextColor.Information` | <p>The text color for the INFORMATION logging level, for log messages written to the PowerShell console.</p><p>The default color is 'White'</p><p>This setting only takes effect when `WriteToHost` is `$true`.  When it is `$false` this setting is ignored.</p> |
| `-WarningTextColor` | `HostTextColor.Warning` | <p>The text color for the WARNING logging level, for log messages written to the PowerShell console.</p><p>The default color is 'Yellow'</p><p>This setting only takes effect when `WriteToHost` is `$true`.  When it is `$false` this setting is ignored.</p> |
| `-ErrorTextColor` | `HostTextColor.Error` | <p>The text color for the ERROR logging level, for log messages written to the PowerShell console.</p><p>The default color is 'Red'</p><p>This setting only takes effect when `WriteToHost` is `$true`.  When it is `$false` this setting is ignored.</p> |
| `-LogFileName` | `LogFile.Name` | The path to the log file.  If LogFile.Name is `$Null`, empty or blank then messages will not be written to a log file. |
| `-IncludeDateInFileName` | `LogFile.IncludeDateInFileName` | <p>A switch parameter that, if set, will include a date in the log file name.  The date will take the form `'_yyyyMMdd'` appended to the end of the file name.  For example, `'Results_20171129.log'`.</p><p>`-IncludeDateInFileName` and `-ExcludeDateFromFileName` cannot both be set at the same time.</p> |
