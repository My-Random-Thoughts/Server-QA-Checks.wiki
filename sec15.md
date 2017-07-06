# c-sec-15-firewall-state (Enabled)
Check if Windows firewall is enabled or disabled for each of the three profiles.  Set to "0" for off, and "1" for on

***
### Input Values
- **DomainProfile** - "0|1"  
- **PublicProfile** - "0|1"  
- **StandardProfile** - "0|1"  


#### Example
  `DomainProfile = '0'`  
  `PublicProfile = '0'`  
  `StandardProfile = '0'`  


### Input Descriptions
- **0** : Disabled  
- **1** : Enabled  


***
### Result And Messages
- **PASS**  
  Windows firewall is set correctly WARNING:
- **WARNING**  
  
- **FAIL**  
  Windows firewall is not set correctly
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
