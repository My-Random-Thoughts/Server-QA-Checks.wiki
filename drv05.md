# drv-05-shared-folders
Check Shared Folders to ensure no additional shares are present.  Shared folders should be documented with a designated team specified as the owner.  Admin shares are automatically excluded.

***
### Input Values
- **IgnoreTheseShares** - List of know shares that can be ignored

#### Example
  `IgnoreTheseShares = ('NetLogon', 'SysVol', '...')`

***
### Result And Messages
- **PASS**  
  No additional shares found
- **WARNING**  
  Shared folders found, check against documentation
- **FAIL**
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
