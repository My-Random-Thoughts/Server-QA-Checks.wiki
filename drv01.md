# drv-01-system-drive-size
Check the system drive is a minimum of 50gb for Windows 2008+ servers (some are reporting 49gb)

***
### Input Values
- **MinimumSystemDriveSize** - Minimum size in GB of the system drive (default: 49)

#### Example
  `MinimumSystemDriveSize = '49'`

***
### Result And Messages
- **PASS**  
  System drive ({letter}) meets minimum required size
- **WARNING**
- **FAIL**  
  System drive ({letter}) is too small, should be {size}gb
- **MANUAL**  
  Unable to get drive size, please check manually
- **NA**

***
### Applies To
- All Servers
