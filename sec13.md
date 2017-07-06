# c-sec-13-rsa-authentication (Enabled)
If server is Domain Controller or a Terminal Server ensure RSA authentication manager is installed and PIN is required to access server.

***
### Input Values
- **ProductNames** - List of product names to search for  


#### Example
  `ProductNames = ('RSA Authentication Manager', 'RSA Authentication Agent')`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  {product} found
- **WARNING**  
  
- **FAIL**  
  RSA software not found
- **MANUAL**  
  
- **NA**  
  Not a domain controller or terminal services server

***
### Applies To
- Domain Controllers

***
### Required Functions
- Check-Software, Check-DomainController, Check-TerminalServer
