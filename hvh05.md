# c-hvh-05-jumbo-frames (Enabled)
Check the network adapter jumbo frame setting.  Should be set to 9000 or more.

***
### Input Values
- **IgnoreTheseAdapters** - List of adapters to ignore this setting for


#### Example
`IgnoreTheseAdapters = List of adapters to ignore this setting for` 


### Input Descriptions
- None

***
### Result And Messages
- **PASS**  
  All network adapters configured correctly
- **WARNING**  
  
- **FAIL**  
  One or more network adapters are not using Jumbo Frames No network adapters found or enabled
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- Hyper-V Host Servers

***
### Required Functions
- Check-NameSpace
