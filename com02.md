# com-02-scom-monitoring-installed
Check relevant monitoring tool agent is installed and that the correct port is open to the management server.  This check will also grab the server and port that the agent talks to from the registry and will try to contact it.

***
### Input Values
- **ProductNames** - List of possible names for the SCOM tool

#### Example
  `ProductNames = ('Microsoft Monitoring Agent', 'System Center Operations Manager', 'Operations Manager Agent')`

***
### Result And Messages
- **PASS**  
  {name} found, Port {port} open to {server}
- **WARNING**
- **FAIL**  
  Monitoring software not found, install required  
  {name} found, Agent not configured with port and/or servername  
  {name} found, Port {port} not open to {server}
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
