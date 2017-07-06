# c-com-01-mcafee-antivirus-installed (Enabled)
Check that McAfee anti-virus is installed and virus definitions are up to date.

***
### Input Values
- **MaximumDATAgeAllowed** - Maximum number of days that DATs are allowed to be out of date|Integer
- **ProductName** - Full name of the McAfee product
- **ProductVersion** - Current version of the product that you are using|Decimal


#### Example
`MaximumDATAgeAllowed = Maximum number of days that DATs are allowed to be out of date|Integer`  
`ProductName = Full name of the McAfee product`  
`ProductVersion = Current version of the product that you are using|Decimal`  


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  McAfee product found, DATs are OK
- **WARNING**  
  
- **FAIL**  
  McAfee product not found, install required DATs are not up-to-date No DAT version found
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- Check-Software
