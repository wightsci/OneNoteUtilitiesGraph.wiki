# Creating content from the command line

## Examples

### Create a new Page for today in the 'Daily Notes' Section
```PowerShell
New-ONPage -uri (Get-ONSections -Filter "displayName eq 'Daily Notes'").pagesUrl -Page (New-ONPageXML -Title (Get-Date).toString("d"))
```