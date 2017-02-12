# com-04-netbackup-agent-installed
Check that the NetBackup agent is installed and that the correct port is open to the management server.  Every single physical server should have the agent installed, all VMware virtual machines should be using VADP backups.  The exceptions to VADPs are set in the `RequiredServerRoles` list.  

***
### Input Values
- **ProductName** - Specific product name to search for
- **RequiredServerRoles** - List of roles that 

#### Example
  `ProductName = 'Symantec NetBackup'`
  `RequiredServerRoles = ('Exchange', 'SQL')`

***
### Result And Messages
- **PASS**  
  {name} found, Port 1556 open to {server}
- **WARNING**
- **FAIL**  
  {name} not found  
  Port 1556 not open to {server}  
  Backup agent software not found, but this server has {role} installed which requires it  
  Backup agent software not found, but this server is a domain controller which requires it
- **MANUAL**  
  Is this server backed up via VADP.?  Manually check vCenter annotations, and look for "NetBackup.VADP: 1"
- **NA**

***
### Applies To
- All Servers
