# Introduction to Pslogg 
Pslogg is a PowerShell module for logging messages to the host, to PowerShell streams, or to a log file.

## Intended Use
Pslogg is intended to be used to log messages from manually executed PowerShell scripts.  For example for logging progress, and success or failure messages, when system administrators are running scripts to make changes to a system or deploy updates.

Pslogg has features designed to help administrators determine whether every step performed by a change script was successful or not:

* Different logging levels can be displayed in different colors in the PowerShell console.  For example, INFORMATION messages may be displayed in white while ERROR messages may be displayed in red.

* User-defined Categories: Users may define categories that different log messages belong to.  This facilitates filtering the log file and also allows different categories to be displayed in different colors in the PowerShell console.  For example, messages with category "Success" might be displayed in green while messages with category "Failure" might be displayed in red.

While Pslogg is designed around scripts that will be run manually, it can also be used in modules or other automated scripts.  To facilitate wiring Pslogg output into monitoring tools or SIEM tools, Pslogg provides the option of routing output to PowerShell streams.

# Getting Started
See the [[Quick Start]] page for how to install Pslogg, and the basics of writing log messages with it.

# Features
The Pslogg module exports four functions:

1. _**Write-LogMessage**_: Writes log messages to the host or to a PowerShell stream, and optionally to a log file;

1. _**Get-LogConfiguration**_: Retrieves a hash table which is a copy of the current configuration settings of the Pslogg module;

1. _**Set-LogConfiguration**_: Sets one or more configuration settings. Use this function to set up the Pslogg module prior to writing any log messages;

1. _**Reset-LogConfiguration**_: Resets the configuration back to its default settings.