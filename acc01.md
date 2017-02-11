# acc-01-local-users

Check all local groups and ensure no additional groups exist. If there is a specific application requirement for local groups then these need to be documented with a designated team specified as the owner.  If you use specific role groups, make sure they are excluded in the settings file.

***
### Input Values
- **IgnoreTheseUsers** - List of known user accounts to ignore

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
