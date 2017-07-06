# c-reg-02-timezone (Enabled)
Check that the server timezone is correct.  Default setting is "(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London"  For Windows 2003, check is "(UTC) Dublin, Edinburgh, Lisbon, London"

***
### Input Values
- **TimeZoneNames** - List of time zone strings to check against.  Different OS versions use different strings.  


#### Example
  `TimeZoneNames = ('(UTC) Dublin, Edinburgh, Lisbon, London', '(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London', '(UTC+00:00) Dublin, Edinburgh, Lisbon, London')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Server timezone set correctly
- **WARNING**  
  
- **FAIL**  
  Server timezone is incorrect and should be set to {string}
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
