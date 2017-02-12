# com-03-sccm-installed
Check relevant SCCM agent is installed, and that the correct port is open to the management server.  This check makes sure that the process CCMEXEC.EXE is running.

***
### Input Values
- None

***
### Result And Messages
- **PASS**  
  SCCM agent found, Port {port} open to {server}
- **WARNING**
- **FAIL**  
  SCCM agent not found, install required  
  SCCM agent found, Agent not configured with port and/or servername  
  SCCM agent found, Port {port} not open to {server}
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
