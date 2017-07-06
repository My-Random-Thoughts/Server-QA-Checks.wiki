# c-sys-06-application-event-log (Enabled)
Check Application Event Log and ensure no errors are present in the last x days.  If found, will return the latest y entries

***
### Input Values
- **EventLogMaxSize** - Maximum size in MB of this event log (default is 16)
- **EventLogRetentionType** - "Overwrite|Archive|Manual"
- **GetLatestEntriesAge** - Return all entries for this number of days|Integer
- **GetLatestEntriesCount** - Return this number of entries|Integer


#### Example
`EventLogMaxSize = Maximum size in MB of this event log (default is 16)`  
`EventLogRetentionType = "Overwrite|Archive|Manual"`  
`GetLatestEntriesAge = Return all entries for this number of days|Integer`  
`GetLatestEntriesCount = Return this number of entries|Integer`  


### Input Descriptions
- **Overwrite** : Overwrite as needed (oldest first)
- **Archive** : Archive log when full
- **Manual** : Do not overwrite (clear manually)


***
### Result And Messages
- **PASS**  
  No errors found in application event log
- **WARNING**  
  Errors were found in the application event log
- **FAIL**  
  
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
