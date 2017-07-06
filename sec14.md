# c-sec-14-firewall-rules (Enabled)
Checks to see if there are any addional firewall rules, and warns if there are any.  This ignores all default pre-configured rules, and netbackup ports rules (1556, 13724).

***
### Input Values
- **IgnoreTheseFirewallAppRules** - List of known firewall rules to ignore


#### Example
`IgnoreTheseFirewallAppRules = List of known firewall rules to ignore` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  No additional firewall rules exist
- **WARNING**  
  One or more additional firewall rules exist, check they are required
- **FAIL**  
  
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
