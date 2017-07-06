# c-sec-11-iis-default-page (Enabled)
Checks to see if the default webpage is present in IIS, it should be removed.

***
### Input Values
- **None**

#### Example
- **None**

### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  IIS Installed, "iisstart.htm" not listed in default documents
- **WARNING**  
  
- **FAIL**  
  IIS Installed, default document "iisstart.htm" configured
- **MANUAL**  
  
- **NA**  
  IIS not Installed

***
### Applies To
- All Servers

***
### Required Functions
- Check-NameSpace
