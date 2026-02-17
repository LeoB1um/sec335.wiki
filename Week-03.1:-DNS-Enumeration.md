# What is DNS Enumeration
DNS enumeration is a process used to uncover all DNS records associated with a domain. This can be used both by Threat actors or Security Professionals since the information is useful to both sides. Essentially it looks for any and all Hostnames, DNS record names, DNS record types, TTLs, and IP addresses related to a domain name. 

[More Information](https://www.recordedfuture.com/threat-intelligence-101/tools-and-techniques/dns-enumeration)

# Interactive commands and their flags
This section shows what commands I used and a short explanation of the various flags and variables.


## DNS/Networking Commands:
- `nslookup <host>`
  - Queries DNS to resolve the specified host using default settings.
- `dig axfr <host>`
- `dig @<dns_server> +short <domain_name>`

Flags/query types:
- `axfr`
  - Requests a full DNS zone transfer for the specified host.
- `@<dns_server>`
  - Specifies which DNS server to query instead of the system default.
- `+short`
  - Displays a concise response, showing only the answer data.

## Nmap
For this lab I used the following nmap commands: 
- `nmap -Pn -p <port number> --open <IP range> -oG <output file>`
- `nmap -sL -q <IP range> -r --dns-servers <IP address>`

Flags:
Here are the used flags and an explanation of what they do:
- `-Pn`
  - Disables host discovery and treats all hosts as online.
- `-p`
  - Specifies the port or ports to scan.
- `--open`
  - Shows only hosts with open ports.
- `-oG`
  - Outputs results in grepable format. Easier to parse with the `grep` command.
- `-sL`
  - Performs a list scan without sending packets.
- `-q`
  - Runs in quiet mode with minimal output.
- `-r`
  - Scans ports in sequential order.
- `--dns-servers`
  - Uses the specified DNS server for name resolution.
- `<port number> 
  - specific port number. Can be single, range, or list. ("x" "x,x" "x-x")
- `<IP range>`
  - A range of IP addresses using CIDR. (10.0.0.0/24)
- `<IP address> 
  - Single IP


## grep commands
- `grep -E <pattern>`
- `grep -v <pattern>`

Flags:

- `-E`
  - Allows complex pattern matching. (Lets you use REGEX)
- `-v`
  - Inverts the match. Shows lines that don't match the pattern.


