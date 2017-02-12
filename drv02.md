# drv-02-min-drive-freespace
Ensure all drives have a minimum % of free space.  The default value is 17%

***
### Input Values
- **IgnoreTheseDrives** - List of drive letters to ignore
- **MinimumDrivePercentFree** - Percentage amount of free space that should exist

#### Example
  `IgnoreTheseDrives = ('A:', 'B:', '...')`  
  `MinimumDrivePercentFree = '17'`

***
### Result And Messages
- **PASS**  
  All drives have the required minimum free space of {0}%
- **WARNING**
- **FAIL**  
  One or more drives were found with less than {0}% free space
- **MANUAL**  
  Unable to get drive information, please check manually
- **NA**

***
### Applies To
- All Servers
