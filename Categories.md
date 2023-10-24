Categories are a way you can group your log messages.  They can be used to search for or filter messages in the log file.  

Each category can also have a color associated with it, used when writing messages to the PowerShell console.  For example, by default messages with category `Success` are written in green while messages with category `Failure` are written in red.  Category colors override MessageLevel colors.  For example, if a message is logged which has MessageLevel `WARNING`, normally written to the PowerShell console in yellow, and Category `Failure`, normally written in red, the resulting text written to the PowerShell console will be red.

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
Use the `-Category` parameter when calling `Write-LogMessage`.

## Example
```powershell
Write-LogMessage 'This is a normal message' -IsInformation
Write-LogMessage 'This is a success message' -Category Success -IsInformation
Write-LogMessage 'This is a failure message'  -Category Failure -IsInformation
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/bc315c5c-b96f-4756-a44b-a447e75267c2)

# Viewing the Existing Categories
Use `Get-LogConfiguration` to retrieve a list of the existing categories.  Within the configuration hashtable, category information is defined under key `CategoryInfo`, as a nested hashtable.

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

# Adding or Updating a Category
Use `Set-LogConfiguration` to add or update a category. This can be done in one of two ways:

1. Via parameter `-CategoryInfoItem`
2. By editing the configuration hashtable

## Via parameter -CategoryInfoItem
Specify the category name and its properties as a two-element array, of the form:

`<category_name>, @{ <property1>=<value1>; <property2>=<value2> }`

If the category name already exists the properties will be updated.  If the category name does not exist in the configuration it will be created.

Only the two supported property names are allowed:

* `IsDefault`: Only one category can have `IsDefault` set.  When you set `IsDefault` on a new or existing category, `IsDefault` will automatically be cleared from all other categories;
* `Color`.

To add or update multiple categories at the same time, specify the categories and their properties via a hashtable, of the form:
```
@{
    <category_name_1> = @{ <property1>=<value1>; <property2>=<value2> }
    <category_name_2> = @{ <property1>=<value1>; <property2>=<value2> }
    ... 
}
```

### Examples
```powershell
Reset-LogConfiguration

Write-Host 'BEFORE:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table

Set-LogConfiguration -CategoryInfoItem FileCopy, @{ Color = 'Blue' }

Write-Host 'AFTER:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/4f309275-f426-49da-8337-58d9a5dfccc8)

In the second listing of the `CategoryInfo` hashtable there's a new category, `FileCopy`.

```powershell
Reset-LogConfiguration

Write-Host 'BEFORE:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table

Set-LogConfiguration -CategoryInfoItem @{ 
                                        FileCopy = @{ Color = 'Blue' } 
                                        FileAdd = @{ Color = 'Cyan' } 
					}

Write-Host 'AFTER:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/b0edfbb4-8102-4f0b-af1d-b4a85cea7ca4)

In the second listing of the `CategoryInfo` hashtable there are two new categories, `FileAdd` and `FileCopy`.

## By Editing the Configuration Hashtable
Use `Get-LogConfiguration` to retrieve a copy of the configuration hashtable, edit it to add or update the categories you want, then use `Set-LogConfiguration` to write the update back again.

Note that `Get-LogConfiguration` returns a _copy_ of the configuration hashtable, not a _reference_ to the live configuration.  Any changes you make to this hashtable won't be reflected in the configuration until you save the updated copy via `Set-LogConfiguration`.  This is done by design.  Only allowing the configuration to be updated via `Set-LogConfiguration` ensures the Pslogg internal state is updated correctly.

### Example
```powershell
Reset-LogConfiguration

Write-Host 'BEFORE:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table

$config.CategoryInfo.FileCopy = @{ Color = 'Blue' } 
Set-LogConfiguration -LogConfiguration $config

Write-Host 'AFTER:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/ab77e90a-0e1f-4626-af25-2ed09d1ad0da)

In the second listing of the `CategoryInfo` hashtable there's a new category, `FileCopy`.

# Removing a Category
Use `Set-LogConfiguration` to remove a category.  This can be done in one of two ways:

1. Via parameter `-CategoryInfoKeyToRemove`
2. By editing the configuration hashtable

## Via parameter -CategoryInfoKeyToRemove
Simply specify the name of the category to remove.

### Examples
```powershell
Reset-LogConfiguration

Write-Host 'BEFORE:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table

Set-LogConfiguration -CategoryInfoKeyToRemove 'PartialFailure'

Write-Host 'AFTER:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/289c36bf-e96a-41f2-b7b2-a5bcf56f6c46)

In the second listing of the `CategoryInfo` hashtable the `PartialFailure` category is gone.

If you have more than one category to remove, specify them in an array.

```powershell
Reset-LogConfiguration

Write-Host 'BEFORE:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table

Set-LogConfiguration -CategoryInfoKeyToRemove 'Success','Failure'

Write-Host 'AFTER:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/717c1731-9d64-49e3-b023-ded7ccbf8abd)

In the second listing of the `CategoryInfo` hashtable both the `Success` and `Failure` categories are gone.

## By Editing the Configuration Hashtable
Use `Get-LogConfiguration` to retrieve a copy of the configuration hashtable, edit it to remove the categories you want, then use `Set-LogConfiguration` to write the update back again.

### Example
```powershell
Reset-LogConfiguration

Write-Host 'BEFORE:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table

$config.CategoryInfo.remove('PartialFailure')
Set-LogConfiguration -LogConfiguration $config

Write-Host 'AFTER:' -ForegroundColor Yellow
$config = Get-LogConfiguration
$config.CategoryInfo | Format-Table
```

produces the following output:

![image](https://github.com/AnotherSadGit/Pslogg_PowerShellLogger/assets/2288373/5bd56afa-3762-47c5-ac70-fa710608b432)

In the second listing of the `CategoryInfo` hashtable the `PartialFailure` category is gone.
