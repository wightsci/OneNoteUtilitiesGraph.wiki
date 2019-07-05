# Creating content from scripts

## Some Examples

### Example - Creating a new NoteBook and populating it with a Section per month and a Page per day
```PowerShell
Import-Module OneNoteUtilitiesGraph
#Create NoteBook
$NoteBook = New-ONNoteBook -DisplayName (Get-Date).Year
#Create Section per Month
(1..12) | % {
    $month = $_; 
    $monthName = (Get-Date -Month $_).ToString('MMMM')
    $Section = New-ONSection -Id $NoteBook.Id -DisplayName $monthName
    #Create Page per Day 
    (1..$([DateTime]::DaysInMonth((Get-Date).Year,$month))) | % {
            $Page = New-ONPageXML -Title $((Get-Date -Year (Get-Date).Year -Month $month -Day $_).toString("dddd dd MMMM yyyy"))
            New-ONPage -URI $Section.pagesURL -Page $Page
    }
}
```
### Example - Creating a new Page in a 'Daily Notes' Section named for today
```PowerShell
Import-Module OneNoteUtilitiesGraph
#Create reference for 'Daily Notes'
$DailyNotes = Get-ONSections "displayname eq 'Daily Notes'"
#Create new XML page
$XmlPage = New-ONPageXML -Title (Get-Date).toString("d")
#Create OneNote Page
$TodaysPage = New-ONPage -Page $XmlPage -Uri $DailyNotes.pagesURL
```