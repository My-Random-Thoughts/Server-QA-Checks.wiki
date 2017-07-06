# c-sec-05-schannel-p5-cipher-order (Enabled)
Ensure the security cipher order is set correctly.  Settings taken from https://www.nartac.com/Products/IISCrypto/Default.aspx using "Best Practices/FIPS 140-2" settings.

***
### Input Values
- **CipherSuiteOrder** - "LARGE"


#### Example
`CipherSuiteOrder = "LARGE"` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  Cipher suite order set correctly
- **WARNING**  
  
- **FAIL**  
  Cipher suite order not set correctly Cipher suite order set to the default value
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
