# acc-02-local-account-names
Checks to see if the local default accounts have been renamed.  The "Administrator" and "Guest" accounts should be.

***
### Input Values
- **InvalidAdminNames** - List of names that the accounts should not be renamed to

#### Example
  `InvalidAdminNames = ('admin', 'guest1', '...')`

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
