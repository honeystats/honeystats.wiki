### General 
  IP addresses - aggregate logs
  
  Country - use geoip processor in kibana on IP addresses
  
  Time of day - aggregate logs
  
  Ports probed?
  
  Services hacked/attempted - based on log source

### SSH
  IP addresses
  
  Source ports
  
  Country - use geoip processor in kibana on IP addresses
  
  Time of day
  
  Usernames
  
  Passwords
  
  Commands entered
  
  Packets?
  
  Bytes?
  
    -script needs to record this information into a log

### Web

  IP addresses
  
  Source ports
  
  Country - use geoip processor in kibana on IP addresses
  
  Time of day
  
  Usernames - filter out injection attempts
  
  Passwords - filter out injection attempts

  Injection vulnerability? - yes/no

  Packets?

  Bytes?

  self.path - (from url)

  origin/referer - header info

  Accept-Language - header info

  User-Agent - header info

  Host - header info

### FTP


### RDP


### possibilities if time

  web - injection commands

  log4j  

  connection length of time
  
  record keystrokes
  
  files downloaded/URLs accessed - possibly infer purpose of attack (botnet, cryptomining, etc)
  
  files accessed - if we are adding files?
  
  time between commands - differentiate human vs script
  
  maybe try p0f? - passive OS fingerprinting