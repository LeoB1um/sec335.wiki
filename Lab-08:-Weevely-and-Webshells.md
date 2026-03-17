# Weevely
Weevely is a web shell designed for post-exploitation activities during penetration testing and red teaming. It works by opening a PHP backdoor.

To use `weevely` you need to first generate an agent by running:

`weevely generate <password> <path/to/agent.php>`

What you need in advance is a simple php webshell. Generating a weevely agent will will turn that php script into payload. The password is whatever you decide it to be. You then use the password you made to connect to your weevely php exploit once the webshell is active on the target. 

For weevely to work it needs to be on the target system and running. 

Once your agent is on the target and running you can use:

`weevely <URL_to_agent.php> <password>`

to connect to the backdoor.

This opens an SSH like interface.

## Stream content
If you are analysing your network with wireshark you will see a difference between the TCP streams of a regular webshell and a weevely webshell you will notice a difference between the two. With a regular webshell you see all the commands being run in plaintext. So you see what the bad actor is looking for or see a history of what commands were run. 

Weevely on the other hand encrypts the command and output you get. So a Blue Teamer would be able to see that there is a weevely webshell active on that machine but would be unable to tell what commands were run or see output. This gives the bad actor some security and ability to remain more undetected since a random string of characters is harder to set up pattern recognition for.


# Reverse Shells 
Reverse shells work by allowing a connection to a system via an open port which can be connected to. 