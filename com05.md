# com-05-last-patch-date
Check server is compliant with patch policy (must be patched to latest released patch level for the customer).  Check date of last patch.  Will issue a `WARNING` when outside of the age allows, and a `FAIL` if outside double that value.

***
### Input Values
- **MaximumLastPatchAgeAllowed** - The maximum number of days allowed without a patching

#### Example
  `MaximumLastPatchAgeAllowed = '35'`

***
### Result And Messages
- **PASS**  
  Windows patches applied
- **WARNING**  
  Server not patched within the last {number} days  
  Operating system not supported by check (Windows 2003)
- **FAIL**  
  Server not patched within the last {number * 2} days  
  No last patch date - server has never been updated
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
