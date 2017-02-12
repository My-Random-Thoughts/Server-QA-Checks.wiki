# drv-06-san-storage
Where SAN storage is used, ensure multipathing software is installed and Dual Paths are present and functioning.  Note: This check only determines if the software is installed

***
### Input Values
- **ProductNames** - List of software to scan for

#### Example
  `ProductNames = ('HDLM GUI', 'SANsurfer', 'Emulex FC', '...')`

***
### Result And Messages
- **PASS**
- **WARNING**
- **FAIL**  
  SAN storage software not found, install required
- **MANUAL**  
  {name} found
- **NA**  
  Not a physical machine

***
### Applies To
- Physical Servers
