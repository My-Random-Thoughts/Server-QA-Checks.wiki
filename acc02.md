# c-acc-02-local-account-names (Enabled)
Checks to see if the default local "Administrator" and "Guest" accounts have been renamed.

***
### Input Values
- **InvalidAdminNames** - List of names that should not be used  


#### Example
- **InvalidAdminNames** = ('Administrator', 'Admin', 'Guest', 'Guest1')  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All local accounts have been renamed
- **WARNING**  
  
- **FAIL**  
  A local account was found that needs to be renamed
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
