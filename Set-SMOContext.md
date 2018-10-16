# Set-SMOContext

## SYNOPSIS
Stores an SMO for use in the current PowerShell session.

## SYNTAX

### AllParameters
```
Set-SMOContext [-SMO] [<Server>] [-Force] [<CommonParameters>]
```

## DESCRIPTION
Sets the session's context so all other SMO cmdlets reference the given SMO for the duration of the PowerShell session.

## EXAMPLES

### Specified SMO

```powershell
C:\PS> $smo = New-SMO
C:\PS> Set-SMOContext -SMO $smo
```

### From the Pipeline

```powershell
C:\PS> New-SMO "sql.contoso.com" | Set-SMOContext
```

## PARAMETERS

### SMO
The SQL Management Object to be set as the session's context.  Use the 'New-SMO' cmdlet to generate.

```yaml
Type: Microsoft.SqlServer.Management.Smo.Server
Parameter Sets: AllParameters
Aliases: 

Required: true
Position: 0
Default Value: 
Pipeline Input: True (ByValue)
```

### Force
Specifies the cmdlet to overwrite the existing SMO session context if one exists.  Without this, if the session's context had been set previously, the cmdlet will fail.

```yaml
Type: switch
Parameter Sets: AllParameters
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: False
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### Microsoft.SqlServer.Management.Smo.Server


## OUTPUTS

### None


## NOTES
