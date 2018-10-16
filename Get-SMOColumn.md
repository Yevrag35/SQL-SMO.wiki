# Get-SMOColumn

## SYNOPSIS
Gets the SQL columns for a given table.

## SYNTAX

### SpecificColumns (Default)
```
Get-SMOColumn [[-Name] [<string[]>]] -Table [<SMOTable>] [<CommonParameters>]
```

### NamesOnly
```
Get-SMOColumn -NamesOnly -Table [<SMOTable>] [<CommonParameters>]
```

## DESCRIPTION
Details column information from one or more tables in a database.

## EXAMPLES

### Get all columns

```powershell
C:\PS> $tbl = Get-SMODatabase master | Get-SMOTable -Name "spt_monitor"
C:\PS> Get-SMOColumn -Table $tbl
```

### Get all columns from all tables from all databases

```powershell
C:\PS> Get-SMODatabase | Get-SMOTable | Get-SMOColumn
```

This could be extremely resource-intensive.

## PARAMETERS

### Table
Specifies the SQL table from which the columns' information is retrieved.

```yaml
Type: SQL.SMO.Databases.SMOTable
Parameter Sets: (All)
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: True (ByValue)
```

### Name
The specific name(s) of (a) column(s) to retrieve.

```yaml
Type: string[]
Parameter Sets: SpecificColumns
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: False
```

### NamesOnly
Specifies to return only the names of a given table's columns.

```yaml
Type: switch
Parameter Sets: NamesOnly
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: False
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### SQL.SMO.Databases.SMOTable


## OUTPUTS

### SQL.SMO.Databases.SMOColumn


### string[]


## NOTES

## RELATED LINKS

[SMOColumn](https://github.com/Yevrag35/SQL-SMO/blob/master/Databases/SMOColumn.cs)