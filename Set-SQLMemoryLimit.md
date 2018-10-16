# Set-SQLMemoryLimit

## SYNOPSIS
Akters the memory limits.

## SYNTAX

### Default (Default)
```
Set-SQLMemoryLimit [[-MinServerMemory] [<Nullable<int>>]] [[-MaxServerMemory] [<Nullable<int>>]] [[-InUnitsOf] <MeasurementUnit>] [<CommonParameters>]
```

## DESCRIPTION
Changes what the current SQL server/instance's memory limit is in the given unit of measurement.

## EXAMPLES

### Set the limits in Gigabytes

```powershell
C:\PS> Set-SQLMemoryLimit -MinServerMemory 8 -MaxServerMemory 12 -InUnitsOf GB
```

## PARAMETERS

### MinServerMemory
Specifies a new value for the minimum SQL memory limit.

```yaml
Type: Nullable<int>
Parameter Sets: Default
Aliases: 

Required: false
Position: 0
Default Value: null
Pipeline Input: False
```

### MaxServerMemory
Specifies a new value for the maximum SQL memory limit.

```yaml
Type: Nullable<int>
Parameter Sets: Default
Aliases: 

Required: false
Position: 1
Default Value: null
Pipeline Input: False
```

### InUnitsOf
Specifies the unit of bytes to set the given values in.

```yaml
Type: SQL.SMO.Config.MeasurementUnit
Parameter Sets: Default
Aliases: 

Required: false
Position: 2
Default Value: MB
Accepted Values: Bytes
                 KB
                 MB
                 GB
Pipeline Input: False
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None


## OUTPUTS

### SQL.SMO.Config.PropertyChanged


## NOTES
