# c-sec-01-schannel-p1-ciphers (Enabled)
Ensure security ciphers are set correctly.  Settings taken from https://www.nartac.com/Products/IISCrypto/Default.aspx using "Best Practices/FIPS 140-2" settings.

***
### Input Values
- **EnabledCiphers** - List of Ciphers that should be enabled
- **DisabledCiphers** - List of Ciphers that should be disabled


#### Example
`EnabledCiphers = List of Ciphers that should be enabled`  
`DisabledCiphers = List of Ciphers that should be disabled`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All ciphers set correctly
- **WARNING**  
  
- **FAIL**  
  One or more ciphers set incorrectly
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
