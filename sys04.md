# c-sys-04-services-not-stopped (Enabled)
Check services and ensure all listed services are set to disabled and are stopped.

***
### Input Values
- **CheckTheseServices** - List of known serivces that should be in a disabled state


#### Example
`CheckTheseServices = List of known serivces that should be in a disabled state` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All services are configured correctly
- **WARNING**  
  
- **FAIL**  
  One or more services are configured incorrectly
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
