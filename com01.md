# com-01-mcafee-antivirus-installed
Check McAfee anti virus is installed and updating automatically.  Also checks that virus definitions are up to date.

***
### Input Values
- **ProductName** - Specific product name to search for
- **ProductVersion** - The minimum version of agent to allow
- **MaximumDATAgeAllowed** - The maximum age of the DAT files to allow (default: 7)

#### Example
`ProductName = 'McAfee VirusScan Enterprise'`  
`ProductVersion = '8.8`  
`MaximumDATAgeAllowed = '7'`

***
### Result And Messages
- **PASS**  
  McAfee product found, DATs are OK
- **WARNING**
- **FAIL**  
  McAfee product not found, install required  
  DATs are not up-to-date  
  No DAT version found
- **MANUAL**
- **NA**

***
### Applies To
- All Servers
