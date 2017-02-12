# hvh-02-no-other-server-roles
Check Hyper-V is the only one installed.  See this list for IDs: [https://msdn.microsoft.com/en-us/library/cc280268(v=vs.85).aspx](https://msdn.microsoft.com/en-us/library/cc280268(v=vs.85).aspx)

***
### Input Values
- **IgnoreTheseRoleIDs** - List of IDs to ignore 

#### Example
  `IgnoreTheseRoleIDs = ('20', '67', '340', '417', '466', '477', '481', '487')`

***
### Result And Messages
- **PASS**  
  No extra server roles or features exist
- **WARNING**
- **FAIL**  
  One or more extra server roles or features exist
- **MANUAL**
- **NA**  
  Not a Hyper-V server

***
### Applies To
- Hyper-V Host Servers
