# Set-SMOConfiguration

## SYNOPSIS
Sets one or more Configuration Properties from the current SMO context with new values.

## SYNTAX

### ViaCommandInput (Default)
```
Set-SMOConfiguration [-Property] [<string>] [-NewValue] [<object>] [<CommonParameters>]
```

### ViaPipelineInput
```
Set-SMOConfiguration [-NewValue] [<object>] -SMOProperty [<SMOProperty>] [<CommonParameters>]
```

## DESCRIPTION
Alters one or more of configuration properties within the given SQL server/instance with different values.

## EXAMPLES

### EXAMPLE 1
Change the specified property to a different value
```powershell
C:\PS> Get-SMOConfiguration MaxDegreeOfParallelism | Set-SMOConfiguration -NewValue 1
```

## PARAMETERS

### Property
The name of the desired configuration property to alter.

```yaml
Type: string
Parameter Sets: ViaCommandInput
Aliases: 

Required: true
Position: 0
Default Value: 
Pipeline Input: False
```

### SMOProperty
The SMOProperty values that are to be altered with new values.

```yaml
Type: SQL.SMO.Config.SMOProperty
Parameter Sets: ViaPipelineInput
Aliases: 

Required: true
Position: named
Default Value: 
Pipeline Input: True (ByValue)
```

### NewValue
Specifies the new value to be given to the specified configuration properties.

```yaml
Type: object
Parameter Sets: (All)
Aliases: 

Required: true
Position: 1
Default Value: 
Pipeline Input: False
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### SQL.SMO.Config.SMOProperty


## OUTPUTS

### SQL.SMO.Config.PropertyChanged


## NOTES

### Warning
This is an 'INSTANT' change on the SQL server's configuration.  Be cautious when adjusting values.
