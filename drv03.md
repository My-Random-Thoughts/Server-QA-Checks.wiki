# drv-03-pagefile-size-location
Check the page file is located on the system root drive and is a fixed size.  If the page file is larger a document detailing the tuning process used must exist and should follow Microsoft best tuning practices ([http://support.microsoft.com/kb/2021748](http://support.microsoft.com/kb/2021748))

***
### Input Values
- **FixedPageFileSize** - Size in MB that the pagefile should be

#### Example
  `FixedPageFileSize = '4096'`

***
### Result And Messages
- **PASS**  
  Pagefile is set correctly
- **WARNING**
- **FAIL**  
  Pagefile is system managed, it should be set to a custom size of {size}mb  
  Pagefile should be set on the system drive, to Custom, with Initial and Maximum sizes set to {size}mb  
  Pagefile does not exist on {letter} drive
- **MANUAL**  
  Unable to get page file information, please check manually
- **NA**

***
### Applies To
- All Servers
