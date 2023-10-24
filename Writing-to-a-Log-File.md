Log messages can be written to a log file, in addition to being written to either the PowerShell host or PowerShell streams.  

Whether messages are written to a log file, and the name of the log file they are written to, depends on the `LogFile` configuration settings.

# Determining Whether a Message Will be Written to a Log File
Whether or not a message is written to a log file depends on:

* The `LogFile` configuration settings, `LogFile.WriteFromScript` and `LogFile.WriteFromHost`.  These determine whether `Write-LogMessage` will write a message to the log file when called from a script or module, or from the PowerShell host, respectively.  By default `LogFile.WriteFromScript = $True` and `LogFile.WriteFromHost = $False`.  So by default, messages written from a script or module are written to a log file and messages written from the PowerShell host are **not** written to a log file.

* The `Write-LogMessage` `-WriteToFile` and `-DoNotWriteToFile` parameters, which override the `LogFile.WriteFromScript` and `LogFile.WriteFromHost` settings for a single message.

## Setting LogFile.WriteFromScript and LogFile.WriteFromHost
These configuration settings must be set via `Set-LogConfiguration`.  They can either be set by updating the `LogFile` configuration hashtable, or via the individual `Set-LogConfiguration` parameters `-EnableFileLoggingFromScript`, `-DisableFileLoggingFromScript`, `-EnableFileLoggingFromHost`, or `-DisableFileLoggingFromHost`.

### Examples
Updating the `LogFile` configuration hashtable:
```powershell
$config = Get-LogConfiguration
$config.LogFile.WriteFromHost = $True                    
Set-LogConfiguration -LogConfiguration $config
```
Using an individual `Set-LogConfiguration` parameter:
```powershell           
Set-LogConfiguration -EnableFileLoggingFromHost
```

## Enabling or Disabling Writing to the Log File for a Single Message
Regardless of whether a log message is being written from a script or from the PowerShell host, the `Write-LogMessage` parameter `-WriteToFile` will force the message to be written to a log file.  Similarly, parameter `-DoNotWriteToFile` will prevent the message from being written to the log file.

### Example
By default messages logged from a script are written to a log file.  This can be overridden for a single message, preventing the message from being written to the file:
```powershell
Write-LogMessage 'This is a test' -DoNotWriteToFile
```

# The Log File Name
The name of the log file is determined by two `LogFile` configuration settings:

* `LogFile.Name`:  The name of the log file.  If the name is specified without a path, or with a relative path, the path to the log file will depend on whether it is being written to from a script or module, or from the PowerShell host.  When writing to a log file from a script or module, a relative path in `LogFile.Name` will be relative to the directory of the calling script.  When writing to a log file from the PowerShell host, a relative path in `LogFile.Name` will be relative to the working directory set in the host.

* `LogFile.IncludeDateInFileName`:  If `$True` then the log file name will have a date, of the form `_yyyyMMdd`, appended to the end of the file name.  For example, `Results_20171129.log`.  The default value is `$True`.

## Setting the Log File Name
The configuration settings related to the log file name must be set via `Set-LogConfiguration`.  They can either be set by updating the `LogFile` configuration hashtable, or via the individual `Set-LogConfiguration` parameters `-LogFileName`, `-IncludeDateInFileName` and `-ExcludeDateFromFileName`.

### Examples
Updating the `LogFile` configuration hashtable:
```powershell
$config = Get-LogConfiguration
$config.LogFile.Name = 'websiteupdate.log'                    
$config.LogFile.IncludeDateInFileName = $False
Set-LogConfiguration -LogConfiguration $config
```
Using individual `Set-LogConfiguration` parameters:
```powershell           
Set-LogConfiguration -LogFileName 'update.log' -ExcludeDateFromFileName
```

## Checking the Log File Full Name
Since the location of the log file may be relative to the calling script or to the PowerShell host working directory, it may be useful to check the full path to the log file.  This can be done by reading configuration setting `LogFile.FullPathReadOnly`.  It will include the current date in the file name, if `LogFile.IncludeDateInFileName` is set.

### Example

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/31be8fa4-1419-4d3b-bdbf-1de59a19154e)

Note that `LogFile.IncludeDateInFileName` is set by default, so there is no need to set it explicitly.

# Overwriting or Appending to File
If a log file already exists at the start of a logging session, log messages can either overwrite the existing contents of the file, or be appended to the end of the existing file.  This behaviour is determined by configuration setting `LogFile.Overwrite`:  If it is set `$True` the contents of the existing file will be overwritten, if it is set `$False` new messages will be appended to the end of the existing file.

If `LogFile.Overwrite` is set `$True` the contents of the log file will only be overwritten by the first message logged in a new PowerShell session.  Subsequent messages written in the same session will be appended to the end of the log file.

## Setting the Overwrite Behaviour
The `LogFile.Overwrite` configuration setting must be set via `Set-LogConfiguration`.  It can either be set by updating the `LogFile` configuration hashtable, or via the individual `Set-LogConfiguration` parameters `-OverwriteLogFile` or `-AppendToLogFile`.

### Examples
Updating the `LogFile` configuration hashtable:
```powershell
$config = Get-LogConfiguration
$config.LogFile.Overwrite = $False
Set-LogConfiguration -LogConfiguration $config
```
Using an individual `Set-LogConfiguration` parameter:
```powershell           
Set-LogConfiguration -AppendToLogFile
```
    
# Related Links
[[Write‐LogMessage]]

[[Get‐LogConfiguration]]

[[Set‐LogConfiguration]]

[[Reset‐LogConfiguration]]