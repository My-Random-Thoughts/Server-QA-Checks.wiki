# acc-01-local-users
Check all local users to ensure that no non-standard accounts exist.  Unless the server is not in a domain, there should be no additional user accounts.  Example standard accounts include "ASPNET", "__VMware"

***
### Input Values
- **IgnoreTheseUsers** - List of known user accounts to ignore

#### Example
  `IgnoreTheseUsers = ('user1', 'user2', '...')`

***
### Result And Messages
- **PASS**  
  No additional local accounts
- **WARNING**
- **FAIL**  
  One or more local groups exist
- **MANUAL**
- **NA**  
  Server is a domain controller

***
### Applies To
- All Servers (Except Domain Controllers)
