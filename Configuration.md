Pslogg exports three configuration-related functions:

1. `Get-LogConfiguration`: Retrieves a copy of the current configuration settings in the form of a hashtable;

2. `Set-LogConfiguration`: Sets one or more configuration settings. Use this function to set up the Pslogg module prior to writing any log messages;

3. `Reset-LogConfiguration`: Resets the configuration back to its default settings.

Pslogg is designed so you only have to set the configuration once per PowerShell session.  For the remainder of the PowerShell session Pslogg will remember the configuration you set.

