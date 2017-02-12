# drv-04-cd-dvd-drive
If a CD/DVD drive is present on the server, confirm it is configured correctly.  If more than one CD/DVD drive exist, one of them must meet this criteria.

***
### Input Values
- **DVDDriveLetter** - Drive letter the CD/DVD drive must be set to (default: R:)

#### Example
  `DVDDriveLetter = 'R:'`

***
### Result And Messages
- **PASS**  
  CD/DVD drive set correctly
- **WARNING**
- **FAIL**  
  CD/DVD drive found, but not configured as {letter}
- **MANUAL**
- **NA**  
  No CD/DVD drives found

***
### Applies To
- All Servers
