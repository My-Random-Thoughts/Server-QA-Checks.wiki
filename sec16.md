# c-sec-16-open-ports (Enabled)
Returns a list of ports that are open, excluding anything lower than 1024 and within the dynamic port range.  Will also exclude other well known ports.  !nIMPORTANT: THIS WORKS FOR LOCAL SERVERS ONLY

***
### Input Values
- **IgnoreThesePorts** - List of port numbers to ignore|Integer


#### Example
`IgnoreThesePorts = List of port numbers to ignore|Integer` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  No extra ports are open
- **WARNING**  
  
- **FAIL**  
  One or more extra ports are open
- **MANUAL**  
  
- **NA**  
  This check is for local servers only

***
### Applies To
- All Servers

***
### Required Functions
- None
