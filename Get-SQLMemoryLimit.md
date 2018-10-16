# Get-SQLMemoryLimit

## SYNOPSIS
Displays the memory limits.

## SYNTAX

### Default (Default)
```
Get-SQLMemoryLimit [[-InUnitsOf] [<MeasurementUnit>]]
```

## DESCRIPTION
Shows what the current SQL server/instance's memory limit in the given unit of measurement.

## EXAMPLES

### Get the memory limit

```powershell
C:\PS> Get-SQLMemoryLimit
```

### Get the limit in Gigabytes

```powershell
C:\PS> Get-SQLMemoryLimit -InUnitsOf GB
```

## PARAMETERS

### InUnitsOf
Specifies the unit of bytes to display the results in.

```yaml
Type: SQL.SMO.Config.MeasurementUnit
Parameter Sets: Default
Aliases: 

Required: false
Position: 0
Default Value: MB
Accepted Values: Bytes
                 KB
                 MB
                 GB
Pipeline Input: False
```

## INPUTS

### None


## OUTPUTS

### SQL.SMO.Config.MemoryProperty


## NOTES
