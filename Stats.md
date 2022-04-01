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
- "@timestamp": timestamp, iso format yyyy-mm-dd hh-mm-ss

- "action": type of HTTP method, "get" or "post"

- "sourceIP": source ip address

- "sourcePort": source port

- "fields":
      

   * "url_path": section of URL after domain name, only available for GET right now
   * "time": time according to server, might remove
   * "username": everything that was typed into the username field, POST only
   * "password": everything that was typed into the password field, POST only
   * "sql": information on potential sql injection attempt, POST only

      - "sql_injection": True if there was a sql injection attempt, False if not
      - "username_injection": True if sql injection attempt in username field, False if not
      - "password_injection": True if sql injection attempt in password field, False if not
      - "username_specified": specific username attacker was trying to get into, field only available if there was a sql injection attempt and a username was specified
      - "success": was the injection successful, True or False, field only available if there was a sql injection attempt
      - "sql_error_sent": error returned, field only available if there was a failed sql injection attempt
      - "attempt": this is the sql injection attempt, will reflect username field or password field, password field if sql injection attempt in both, field only available if there was an attempt
   * "oscommand_injection": information on potential command injection attempt, POST only

      - "attempt": True if there was a command injection attempt, False if not
      - "injection_string": injected string/command, empty string if "attempt" is False

   * "headers": header information, POST only
   * "parsed_headers": header information parsed for usability, POST only
      - "languages": list of languages 
      - "proxy": is there a proxy used? true if X-Forwarded-For header is set and not equal to ip, false otherwise (may contain false negatives)
      - "proxy_ip": IP address of proxy, only exists if "proxy"==True
      - "user_agent": parsed user agent fields
         * "device": Device data
            - "brand": device brand
            - "family": device family
            - "model": device model
         * "os": OS data
            - "family": operating system name
            - "major":
            - "minor":
            - "patch": patch number
            - "patch_minor": null
         * "string": user agent string, same as above
         * "user_agent": Browser data
            - "family": name of browser used (may mention if mobile version is used)
            - "major":
            - "minor":
            - "patch": patch number

  
  Country - use geoip processor in kibana on IP addresses

  Packets?

  Bytes?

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