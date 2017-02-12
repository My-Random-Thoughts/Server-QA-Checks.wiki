# drv-07-disk-management-agent
Check local disk array management agent is installed on the server.  Note: This check only determines if the software is installed

***
### Input Values
- **ProductNames** - List of software to scan for

#### Example
  `ProductNames = ('HP Array Configuration Utility', 'Dell OpenManage Server Administrator', '...')`

***
### Result And Messages
- **PASS**
- **WARNING**
- **FAIL**  
  Disk management software not found, install required
- **MANUAL**
  {name} found
- **NA**  
  Not a physical machine

***
### Applies To
- Physical Servers
