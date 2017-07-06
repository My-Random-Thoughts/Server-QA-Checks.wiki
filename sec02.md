# c-sec-02-schannel-p2-hashes (Enabled)
Ensure hashes are set correctly.  Settings taken from https://www.nartac.com/Products/IISCrypto/Default.aspx using "Best Practices/FIPS 140-2" settings.

***
### Input Values
- **EnabledHashes** - List of hashes that should be enabled
- **DisabledHashes** - List of hashes that should be disabled


#### Example
`EnabledHashes = List of hashes that should be enabled`  
`DisabledHashes = List of hashes that should be disabled`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All hashes set correctly
- **WARNING**  
  
- **FAIL**  
  One or more hashes set incorrectly
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
