# Get-SMOTable

## SYNOPSIS
Gets the SQL tables for a given database.

## SYNTAX

### SpecificTables (Default)
```
Get-SMOTable [[-Name] [<string[]>]] -Database [<SMODatabase>] [<CommonParameters>]
```

### NamesOnly
```
Get-SMOTable -NamesOnly -Database [<SMODatabase>] [<CommonParameters>]
```

## DESCRIPTION
Details table information from one or more databases.

## EXAMPLES

### Get all tables

```powershell
C:\PS> $db = Get-SMODatabase master
C:\PS> Get-SMOTable -Database $db
```

### Get specific tables

```powershell
C:\PS> Get-SMODatabase master | Get-SMOTable -Name "MSreplication_options", "spt_monitor"
```

### Get only the table names

```powershell
C:\PS> $db = Get-SMODatabase master
C:\PS> $db | Get-SMOTable -NamesOnly
```

## PARAMETERS

### Database
Specifies the SQL database to retrieve the tables from.

```yaml
Type: SQL.SMO.Databases.SMODatabase
Parameter Sets: (All)
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: True (ByValue)
```

### Name
Specifies the name(s) of specific SQL tables to retrieve.  If this parameter is not specified, all tables will be returned.

```yaml
Type: string[]
Parameter Sets: SpecificTables
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: False
```

### NamesOnly
Specifies to return only the names of all database tables.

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

### SQL.SMO.Databases.SMODatabase


## OUTPUTS

### SQL.SMO.Databases.SMOTable


### string[]


## NOTES

## RELATED LINKS

[SMOTable](https://github.com/Yevrag35/SQL-SMO/blob/master/Databases/SMOTable.cs)