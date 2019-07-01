# Using OData filters to find the information you need

The OData version supported by Microsoft Graph is v4.0:

[https://www.odata.org/documentation/](https://www.odata.org/documentation/)

Like any other data storage system the Microsoft Graph uses the idea of fields to describe the data it stores. One of the things to remember is that just because a field fulfills a particular purpose it does not mean it has the same name. For example, a NoteBook, SectionGroup or Section stores its name in the ``displayName`` field. A Page stores its name in the ``Title`` field.

Filtering is case-sensitive so it is recommended to lowercase your search term:

``startswith(tolower(displayName),'june')``

### Some Examples

```Powershell
Get-ONPages -Filter "contains(title,'2014')"

Get-ONPages -Filter "parentSection/displayName eq 'General'"

Get-ONPages -Filter "startswith(title,'Monday')"

Get-ONSections -Filter "displayName eq 'General'"

```