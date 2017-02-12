# acc-05-service-logon-accounts
Checks all services to ensure no user accounts are assigned. If specific application service accounts are required then they should be domain level accounts (not local) and restricted from interactive access by policy.

***
### Input Values
- **IgnoreTheseUsers** - List of known user accounts to ignore

#### Example
  `IgnoreTheseUsers = ('user1', 'user2', '...')`

***
### Result And Messages
- **PASS**  
  No services found running under a local accounts
- **WARNING**
- **FAIL**  
  One or more services was found to be running under local accounts
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
