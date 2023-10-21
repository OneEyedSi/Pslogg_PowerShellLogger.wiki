# Installation
Install Pslogg from the [PowerShell Gallery](www.powershellgallery.com/packages/Pslogg/) via PowerShellGet.  Run the following command from a PowerShell console running under **Administrator privileges**:

```powershell
install-module -Name Pslogg -Repository 'PSGallery'
```

## If you're behind a proxy server
```powershell
$proxyCredential = Get-Credential -Message 'Please enter credentials for proxy server'
install-module -Name Pslogg -Repository 'PSGallery' `
    -Proxy 'http://...' -ProxyCredential $proxyCredential
```
(replace the 'http://...' with the correct URL for your proxy server)

# Writing your First Log Messages
Assuming Pslogg has been installed via `install-module` it will be available to use in any PowerShell session.  

Use `Write-LogMessage` to write log messages.  By default `Write-LogMessage` will write an INFORMATION message to the PowerShell host, usually the PowerShell console.

For your first log message type the following into your PowerShell console:

```powershell
write-logmessage "hello world!"
```

You should see a message similar to the following written to the PowerShell console:

```
2023-10-01 12:13:10.604 | [CONSOLE] | Progress | INFORMATION | hello world!
```

By default the various fields in the full message are pipe-separated with the "|" symbol.

The default fields in the log message are:

```
{Timestamp} | {CallerName} | {Category} | {MessageLevel} | {Message}
```

where:
* `{Timestamp}` is the current date and time;
* `{CallerName}` is the name of the calling function, or calling script if `Write-LogMessage` is called from a script outside of a function.  In this case `Write-LogMessage` has been called directly from the PowerShell console so the caller is `[CONSOLE]`;
* `{Category}` is the category the message belongs to.  By default messages belong to the `Progress` category;
* `{MessageLevel}` is the logging level the message was written at.  By default messages are written at logging level INFORMATION.  Valid logging levels are VERBOSE, DEBUG, INFORMATION, WARNING and ERROR;
* `{Message}` is the message text to be logged.

## Further Information

[[Setting the Message Format|Message Format]]

# Logging Messages at Different Logging Levels
Try logging an error message:

```powershell
write-logmessage "Oh no, it's all gone wrong!" -iserror
```

You should see a message similar to the following written to the PowerShell console, in red text:

```
2023-10-01 12:25:18.929 | [CONSOLE] | Progress | ERROR | Oh no, it's all gone wrong!
```

Notice that the message level is now ERROR.

Pslogg provides different switches to write messages at different logging levels:
* `-IsVerbose`
* `-IsDebug`
* `-IsInformation`
* `-IsWarning`
* `-IsError`

Each log level will be written to the PowerShell console in its own color.  The default colors are:
* VERBOSE: White
* DEBUG: White
* INFORMATION: White
* WARNING: Yellow
* ERROR: Red

## Further Information

[[Displaying and Suppressing Messages using Session Logging Level|Logging Levels#displaying-and-suppressing-messages-using-session-logging-level]]

# The Four Pslogg Functions
The Pslogg module exports four functions:

1. **[[Write‐LogMessage]]**: Writes log messages to the host or to a PowerShell stream, and optionally to a log file;

1. **[[Get‐LogConfiguration]]**: Retrieves a hash table which is a copy of the current configuration settings of the Pslogg module;

1. **[[Set‐LogConfiguration]]**: Sets one or more configuration settings. Use this function to set up the Pslogg module prior to writing any log messages;

1. **[[Reset‐LogConfiguration]]**: Resets the configuration back to its default settings.

# Detailed Help in PowerShell
Once the Pslogg module has been imported into the local PowerShell session, help is available for each of the functions exported from the module. 

For example, to see help about the `Write-LogMessage` function enter the following in the PowerShell console:

```powershell
help Write-LogMessage -full
```

# Further Information

[[Logging Levels]]

[[Setting the Message Format|Message Format]]

[[Configuration]]

[[Categories]]

[[Writing to a Log File]]