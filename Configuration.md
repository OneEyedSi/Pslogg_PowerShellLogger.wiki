Pslogg exports three configuration-related functions:

1. **[[Get‐LogConfiguration]]**: Retrieves a copy of the current configuration settings in the form of a hashtable;

2. **[[Set‐LogConfiguration]]**: Sets one or more configuration settings. Use this function to set up the Pslogg module prior to writing any log messages;

3. **[[Reset‐LogConfiguration]]**: Resets the configuration back to its default settings.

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
2. By taking a copy of the configuration hashtable via `Get-LogConfiguration`, editing it, then saving the edited hashtable via `Set-LogConfiguration -LogConfiguration`.

For details and examples, see [[Set‐LogConfiguration]].

# Further Information

[[Get‐LogConfiguration]]

[[Set‐LogConfiguration]]

[[Reset‐LogConfiguration]]

[[Logging Levels]]

[[Message Format]]

[[Categories]]

[[Writing to a Log File]]