Categories are a way you can group your log messages.  They can be used to search for or filter messages in the log file.  Each category can also have a color associated with it, used when writing messages to the PowerShell console.  For example, by default messages with category `Success` are written in green while messages with category `Failure` are written in red.

Several categories are created by default.  You can also create your own categories with any names you like.

# Default Categories
The following categories are created by default:

| Category | Color for Messages |
| -------- | ------------------ |
| Progress | [not specified = default color]     |
| Success  | Green              |
| Failure  | Red                |
| PartialFailure | Yellow       |

The `Progress` category is the default category.  Unless you specify another category when you write a message, the message will be logged with category `Progress`.

# Specifying a Category when Writing a Log Message
Use the `-Category` parameter when calling _Write-LogMessage_.

## Example
```powershell
Write-LogMessage 'This is a normal message' -IsInformation
Write-LogMessage 'This is a success message' -Category Success -IsInformation
Write-LogMessage 'This is a failure message'  -Category Failure -IsInformation
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/bc315c5c-b96f-4756-a44b-a447e75267c2)

# Viewing the Existing Categories
Use _**Get-LogConfiguration**_ to retrieve a list of the existing categories.  Within the configuration hashtable, category information is defined under key `CategoryInfo`, as a nested hashtable.

## Example
```powershell
$config = Get-LogConfiguration
$config.CategoryInfo
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/5c686543-01ac-4f21-943b-44f59a700eed)

Each category can have two optional properties defined:

* `IsDefault`: Indicates which category will be used by default in a log message, if no `-Category` is specified in `Write-LogMessage`;
* `Color`: The text color for messages of the specified category, when they are written to the PowerShell console.