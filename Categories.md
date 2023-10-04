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

# Removing a Category
Use _**Set-LogConfiguration**_ to remove a category.  This can be done in one of two ways:

1. Via parameter `-CategoryInfoKeyToRemove`
2. By editing the configuration hashtable

## Via parameter -CategoryInfoKeyToRemove
Simply specify the name of the category to remove.

### Example
```powershell
$config = Get-LogConfiguration
$config.CategoryInfo

Set-LogConfiguration -CategoryInfoKeyToRemove 'PartialFailure'

$config = Get-LogConfiguration
$config.CategoryInfo
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/771cdfb3-ddaf-434f-929e-6ea1f617773c)

In the second listing of the CategoryInfo hashtable the `PartialFailure` is gone.

If you have more than one category to remove, specify them in an array.

```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.CategoryInfo

Set-LogConfiguration -CategoryInfoKeyToRemove 'Success','Failure'

$config = Get-LogConfiguration
$config.CategoryInfo
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/1ac7fbc3-0235-4caa-b13d-934eecf026e5)

## By Editing the Configuration Hashtable
Use _**Get-LogConfiguration**_ to retrieve a copy of the configuration hashtable, edit it to remove the categories you want, then use _**Set-LogConfiguration**_ to write the update back again.

Note that _Get-LogConfiguration_ returns a _copy_ of the configuration hashtable, _not a reference_ to the live configuration.  Any changes you make to this hashtable won't be reflected in the configuration until you save the updated copy via _Set-LogConfiguration_.  This is done by design.  Only allowing the configuration to be updated via _Set-LogConfiguration_ ensures the Pslogg internal state is updated correctly.

### Example
```powershell
Reset-LogConfiguration
$config = Get-LogConfiguration
$config.CategoryInfo

$config.CategoryInfo.remove('PartialFailure')
Set-LogConfiguration -LogConfiguration $config

$config = Get-LogConfiguration
$config.CategoryInfo
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/87121768-abb4-4d9a-80bd-3754b30e0739)
