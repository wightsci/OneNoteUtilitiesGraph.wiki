# Using the pipeline

Many of the OneNoteUtilitiesGraph commands accept pipelined input. This allows you to string them together with other PowerShell commands that might not have been designed with OneNote in mind as well as other OneNoteUtilitiesGraph commands.

### Example 1:
```PowerShell
Get-ONPages -Filter "title eq 'Data Tables'" | Get-ONElement -DataId 'myTable' | Get-ONTableAsObject | Export-CSV -Path .\myTable.csv -NoTypeInformation
```

