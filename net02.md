# c-net-02-unused-network-interfaces (Enabled)
Check there are no unused Network interfaces on the server.  We define "not in use" by showing any ENABLED NICs that are set to DHCP.  All NICs should have a statically assigned IP address.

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
  No DHCP enabled adapters found
- **WARNING**  
  
- **FAIL**  
  DHCP enabled adapters found
- **MANUAL**  
  
- **NA**  
  

***
### Applies To
- All Servers

***
### Required Functions
- None
