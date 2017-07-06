# c-sec-04-schannel-p4-protocols (Enabled)
Ensure protocols are set correctly.  Settings taken from https://www.nartac.com/Products/IISCrypto/Default.aspx using "Best Practices/FIPS 140-2" settings.

***
### Input Values
- **DisabledProtocols** - List of protocols that should be disabled


#### Example
`DisabledProtocols = List of protocols that should be disabled` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All protocols set correctly
- **WARNING**  
  
- **FAIL**  
  One or more protocols set incorrectly
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
