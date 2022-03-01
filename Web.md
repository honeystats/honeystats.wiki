## About
   The HTTP web honeypot is integrated into our Honeystats honeypot. It is a Python-based web server that uses HTML for web pages. The honeypot logs all user activity on the website and provides insight into the data using the visualization tool Kibana. Kibana is an open-source tool for Elastic Search visualization. 
   
## A Fake Website To Lure Attackers In
The customer-facing web interface is created using HTML and CSS. The framework is created in Python3 using SimpleRequestHandler of the http.server library. The website mimics an Admin Console to a protected network with username and password text fields, which can be exploited by potential attackers. We maintain logs for every login attempt into the Admin Console. The logs record various information like username, password, injection attempts and information from the http response.

insert image of the website


## Fake Vulnerabilities On The Website

The webpage has been created to mimic vulnerabilities that convince the attacker that their exploits are successful.

### 1. Directory Traversal

A Directory or Path Traversal Attack is an HTTP attack that allows attackers to access restricted directories on the webserver, allowing them access to other parts of the file system, gathering more information and compromising the system. We log any Path Traversal attempts and log them as an attempt to traversal. By gathering this information, we hope to get some insight into commonly used traversal hacks by attackers worldwide.

### 2. SQL Injection

SQL Injection is a very common form of web-facing attack, where the attacker uses malicious SQL code to manipulate the backend database to access information that was not intended to be displayed. Often such a vulnerability exposes crucial customer and company information like usernames, passwords, payment information, addresses etc. Even though this vulnerability has been known for over 20 years, it still ranks number 3 in the OWASP's Top 10 for web vulnerabilities. The honeypot logs all SQL injection attempts, throwing appropriate real-world errors and outputs.

### 3. Command Injection

This type of attack works by altering the parameters of a web application to gain access to the system behind it and to perform a malicious attack different from the usual behaviour of the web application. If successfully exploited, this attack enables the attacker to execute commands on the webserver as though from a terminal. OS command injection allows an attacker to execute arbitrary operating system commands on the server that is running an application, and typically fully compromise the application and all its data. The attacker can this vulnerability to compromise other parts of the hosting infrastructure, exploiting trust relationships to pivot the attack to other systems within the organization. The honeypot detects all injection attemp> ts and logs them. Additionally, the website responds with outputs that make the attacker believe that the exploit was successful. By logging this information we hope to see common attack strings, frequency of attempts etc.

## Integration With Kibana

Kibana is an open-source software that can be used to visualize the outputs of Elastic Search and manipulate the Elastic Stack. We integrate our Python framework with Kibana using the Elasticsearch module. The logs are directly sent over to Elastic Search from the Python code in JSON format. The data thus received in Kibana can be manipulated and visualized, resulting in some very interesting dashboards.
