# com-06-wsus-server
Check that a WSUS server has been specified and that the correct port is open to the management server.

***
### Input Values
- None

***
### Result And Messages
- **PASS**  
  WSUS server configured, Port {port} open to {server}
- **WARNING**
- **FAIL**  
  WSUS server has not been configured  
  WSUS server configured, Port {port} not open to {server}
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
