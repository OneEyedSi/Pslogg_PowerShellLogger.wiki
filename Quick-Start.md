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

Use **_Write-LogMessage_** to write log messages.  By default _Write-LogMessage_ will write an INFORMATION message to the PowerShell host, usually the PowerShell console.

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

## Logging Messages at Different Logging Levels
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

## Setting the Logging Level of a Message Programmatically
Sometimes you may want to set the logging level of a message programmatically, depending on the outcome of some process.  In that case you can set the logging level using the `-MessageLevel` parameter.

For example, copy the following code into your PowerShell console and run it:

```powershell
for($i = 1; $i -le 3; $i++)
{
    $messageLevel = 'INFORMATION'
    if ($i -eq 2) { $messageLevel = 'WARNING' }
    Write-LogMessage "This is message number $i" -MessageLevel $messageLevel
}
```

You should see output similar to the following written to the PowerShell console:

```
2023-10-01 12:46:03.827 | [CONSOLE] | Progress | INFORMATION | This is message number 1
2023-10-01 12:46:03.874 | [CONSOLE] | Progress | WARNING | This is message number 2
2023-10-01 12:46:03.918 | [CONSOLE] | Progress | INFORMATION | This is message number 3
```

Message number 2, the WARNING message, should be written in yellow.

# Further Information

[[Displaying and Suppressing Messages using Session Logging Level|Logging Levels#displaying-and-suppressing-messages-using-session-logging-level]]

[[Setting the Message Format|Message Format]]