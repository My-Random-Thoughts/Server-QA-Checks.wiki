# c-acc-01-local-users (Enabled)
Check all local users to ensure that no non-standard accounts exist.  Unless the server is not in a domain, there should be no additional user accounts.  Example standard accounts include "ASPNET", "__VMware"

***
### Input Values
- **IgnoreTheseUsers** - List of know user or groups accounts to ignore


#### Example
`IgnoreTheseUsers = List of know user or groups accounts to ignore` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  No additional local accounts exist
- **WARNING**  
  
- **FAIL**  
  One or more local accounts exist
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
