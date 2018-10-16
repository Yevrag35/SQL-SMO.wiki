# Get-SMODatabase

## SYNOPSIS
Gets one or more SQL databases from the current context's connection.

## SYNTAX

### SpecificDBs (Default)
```
Get-SMODatabase [[-Database] [<string[]>]]
```

### NamesOnly
```
Get-SMODatabase -NamesOnly
```

## DESCRIPTION
Retrieves information about the specified SQL databases from the SMO context.  The list of databases to query will be pulled dynamically.

## EXAMPLES

### Get the 'master' database

```powershell
C:\PS> Get-SMODatabase master
```

### Get 'all' databases.

```powershell
C:\PS> Get-SMODatabase
```

### Get the DB names only

```powershell
C:\PS> Get-SMODatabase -NamesOnly
```

## PARAMETERS

### Database
The name of the database(s) to retrieve information for.

```yaml
Type: string[]
Parameter Sets: SpecificDBs
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: False
Dynamic: true
```

### NamesOnly
Only displays the database name in the resulting output.

```yaml
Type: switch
Parameter Sets: NamesOnly
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: False
```

## INPUTS

### None


## OUTPUTS

### SQL.SMO.Databases.SMODatabase


### string[]


## NOTES

## RELATED LINKS

[SMODatabase](https://github.com/Yevrag35/SQL-SMO/blob/master/Databases/SMODatabase.cs)