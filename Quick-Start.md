# Introduction to Pslogg 
Pslogg is a PowerShell module for logging messages to the host, to PowerShell streams, or to a log file.

## Intended Use
Logging success or errors from PowerShell scripts executed manually.  For example, when system administrators are running scripts to make changes to a system or deploy updates.

Pslogg has features designed to help administrators determine whether every step performed by a change script was successful or not:

* Different logging levels displayed in different colors in the PowerShell console.  For example, INFORMATION messages may be displayed in white while ERROR messages may be displayed in red.

* User-defined Categories: Users may define categories that different log messages belong to.  This facilitates filtering the log file and also allows different categories to be displayed in different colors in the PowerShell console.  For example, messages with category "Success" might be displayed in green while messages with category "Failure" might be displayed in red.

While Pslogg is designed around scripts that will be run manually, it can also be used in modules or other automated scripts.  To facilitate wiring Pslogg output into monitoring tools or SIEM tools, Pslogg provides the option of routing output to PowerShell streams.

# Installation
Install Pslogg from the [PowerShell Gallery](www.powershellgallery.com/packages/Pslogg/) via PowerShellGet.  Run the following command from a PowerShell console running under **Administrator privileges**:

```powershell
install-module -Name Pslogg -Repository 'PSGallery'
```

## If you're behind a proxy server:
```powershell
$proxyCredential = Get-Credential -Message 'Please enter credentials for proxy server'
install-module -Name Pslogg -Repository 'PSGallery' `
    -Proxy 'http://...' -ProxyCredential $proxyCredential
```
(replace the 'http://...' with the correct URL for your proxy server)

# Writing your First Log Messages
After installing the Pslogg module on your machine, import it into your current PowerShell session:

```powershell
import-module Pslogg
```

Once Pslogg is imported into your current session, use **_Write-LogMessage_** to write log messages.  By default _Write-LogMessage_ will write an INFORMATION message to the PowerShell host, usually the PowerShell console.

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
{Timestamp:yyyy-MM-dd hh:mm:ss.fff} | {CallerName} | {Category} | {MessageLevel} | {Message}
```

where:
* _{Timestamp}_ is the current date and time;
* _{CallerName}_ is the name of the calling function, or calling script if _Write-LogMessage_ is called from a script outside of a function.  In this case _Write-LogMessage_ has been called directly from the PowerShell console so the caller is `[CONSOLE]`;
* _{Category}_ is the category the message belongs to.  By default messages belong to the "Progress" category;
* _{MessageLevel}_ is the logging level the message was written at.  By default messages are written at logging level INFORMATION.  Valid logging levels are ERROR, WARNING, INFORMATION, DEBUG and VERBOSE;
* _{Message}_ is the message text to be logged.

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
* -IsError
* -IsWarning
* -IsInformation
* -IsDebug
* -IsVerbose

Each log level will be written to the PowerShell console in its own color.  The default colors are:
* ERROR: Red
* WARNING: Yellow
* INFORMATION: White
* DEBUG: White
* VERBOSE: White