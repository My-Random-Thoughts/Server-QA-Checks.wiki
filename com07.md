# com-07-sentinel-agent-installed
Check sentinel monitoring agent is installed, and that the correct port is open to the management server

***
### Input Values
- None

***
### Result And Messages
- **PASS**  
  Sentinel agent found, Port {port} open to {server}
- **WARNING**
- **FAIL**  
  Sentinel agent not found, install required  
  Port {0} not open to {1}
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
