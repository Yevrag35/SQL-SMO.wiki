# Get-SMOConfiguration

## SYNOPSIS
Gets one or more Configuration Properties from the current SMO context.

## SYNTAX

### All Parameters
```
Get-SMOConfiguration [[-Property] [<string[]>]] [-IncludeInvalidProperties] [<CommonParameters>]
```

## DESCRIPTION
Retrieves one, more, or all of the configuration properties within the given SQL server/instance, and displays their values.

## EXAMPLES

### Get all properties

```powershell
C:\PS> Get-SMOConfiguration
```

### Get specific properties

```powershell
C:\PS> Get-SMOConfiguration MaxDegreeOfParallelism, NetworkPacketSize, DefaultFullTextLanguage
```

## PARAMETERS

### Property
The name(s) of the desired configuration properties to display.

```yaml
Type: string[]
Parameter Sets: All Parameters
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: False
Dynamic: true
```

### IncludeInvalidProperties
When specified without providing property values, it will also return configuration properties that do not have values.

```yaml
Type: switch
Parameter Sets: All Parameters
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: False
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None


## OUTPUTS

### SQL.SMO.Config.SMOProperty
Displays the name, config value, and whether the running value matches the config value.

## NOTES

## RELATED LINKS

[SMOProperty](https://github.com/Yevrag35/SQL-SMO/blob/master/Config/SMOProperty.cs)