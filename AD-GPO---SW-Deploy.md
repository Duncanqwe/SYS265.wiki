* [This](https://blog.netwrix.com/2018/06/26/managing-ous-and-moving-their-objects-with-powershell/) is what I used to figure out the commands
* Create a new OU in AD: `New-ADOrganizationalUnit`
* Moving a User or Computer in AD:`Move-ADObject -Identity "PATH" -TargetPath "PATH"`
* Removing OU `Remove-ADOrganizationalUnit -Identity "PATH" -Recursive`
* Check event logs with powershell `Get-Event-Log -Logname System -Message *putty*`