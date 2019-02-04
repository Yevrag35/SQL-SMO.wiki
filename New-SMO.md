# New-SMO

## SYNOPSIS
Creates a SQL Management Object.

## SYNTAX

### AllParameters
```
New-SMO -ServerName [<string>] [[-InstanceName] [<string>]] [[-SQLCredential] [<pscredential>]] [<CommonParameters>]
```
### UsingSSL
```
New-SMO -ServerName [<string>] [[-InstanceName] [<string>]] [[-SQLCredential] [<pscredential>]] -EncryptConnection [-TrustServerCertificate [<bool>]] [<CommonParameters>]
```

## DESCRIPTION
Creates a SQL Management Object against the specified SQL server/instance using either current session credentials (Kerberos/NTLM) or specified credentials for SQL Authentication.  The object is the typical .NET object that you normally would get if ran through the connection process normally.  Be cautious when enumerating this object as it can put quite a load on the SQL server and consume quite a bit of memory in the PowerShell session.

## EXAMPLES

### All Parameters

```powershell
C:\PS> $smo = New-SMO -ServerName "sql.contoso.com" -InstanceName "DataWarehouse" -SQLCredential (Get-Credential sa) -EncryptConnection -TrustServerCertificate $false
```

## PARAMETERS

### ServerName
The Fully-Qualified Domain Name or NetBIOS name of the server to connect to.

```yaml
Type: string
Parameter Sets: AllParameters
Aliases: 

Required: false
Position: 0
Default Value: localhost
Pipeline Input: False
```

### InstanceName
The name of the SQL Instance on the specified SQL server to connect to.

```yaml
Type: string
Parameter Sets: AllParameters
Aliases: 

Required: false
Position: 1
Default Value: 
Pipeline Input: False
```

### SQLCredential
The SQL login credentials used in the connection string.

```yaml
Type: pscredential
Parameter Sets: AllParameters
Aliases: 

Required: false
Position: named
Default Value: 
Pipeline Input: false
```

### EncryptionConnection
Specifies to use an SSL connection to the instance.

```yaml
Type: SwitchParameter
ParameterSets: UsingSSL
Aliases:

Required: true
Position: named
Default Value:
Pipeline Input: false
```

### TrustServerCertificate
Specifies to either whether to implicitly trust the SSL certificate that is presented from the SQL instance.  A '$false' value indicates that the server certificate must be properly signed and trusted by both parties.

```yaml
Type: bool
ParameterSets: UsingSSL
Aliases: 

Required: false
Position: named
Default Value: $false
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None


## OUTPUTS

### Microsoft.SqlServer.Management.Smo.Server


## NOTES

### CPU and Memory Warning
Be cautious when enumerating this object as it can put quite a load on the SQL server and consume quite a bit of memory in the PowerShell session.

## RELATED LINKS

[Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.management.smo.server)