This assignment had us doing some more in depth recon using a couple of tools:
> Still very top level stuff

- Wireshark
- Ping
- Fping
- Nmap

All files made for this assignment can be found [here!](../tree/main/week02/2.1)

## Wireshark

We used Wireshark to get more output from the rest of the tools we used, study network packets.


## Ping

We used `ping` to create a list of "UP" ip addresses with [script.bash](../tree/main/week02/2.1/script.bash)

it just makes a list of up ips by searching for text that only shows up in a successful ip ping line and then appending the ip to [sweep.txt](../tree/main/week02/2.1/sweep.txt).

## Fping

`fping` is just like `ping` but its fast. Its able to do multiple things at once, unlike ping which only does one at a time. 

The script I used for this is [fping.bash](../tree/main/week02/2.1/fping.bash)

It takes the found ips from the first script and checks to see who gives a response. 

In the command I used the flags:

- `-a` - Shows only hosts that respond
- `-e` - Shows how long a response took and gives the output latency
- `-f` - reads targets from a file

which is what is output into [sweep2.txt](../tree/main/week02/2.1/sweep2.txt)

## Nmap

Nmap is a network discovery tool allowing you to identify live hosts, open ports, running services. Its a fundamental tool for mapping networks and assessing security as it allows you to detect vulnerabilities. (also exploit them. It is also one of the oldest tools, remaining relevant since 1997.

The script I made for this assignment: [nmapscan.bash](../tree/main/week02/2.1/nmapscan.bash)

this script does a loop for ip address in the range of `10.0.5.2-50` through the `nmap -n -vv -sn <ip>` command

Flags:
- `-n`: No DNS resolution, only shows ip addresses. Makes scans faster
- `-vv`: Very Verbose - more output detail
- `-sn`: Host Discovery Only - checks what hosts are alive

### Troubleshooting for nmap
This was the only script I got a bit stuck on. I learned about creating an inverted if statement in bash.
to do so you just need to add `[ ! -z $var ]` paying attention to the spacing.

- `!` - Negates the output. E.G if something is NOT then do this. 
- `-z $var` - true if `$var` is empty`

So essentially the output for myscript is if `$var` is not full, then do nothing, if it has a value, appennd `$ip` to `sweep3.txt`.

But other than the nmap script giving me problems, it was a fairly simple lab. 

>[!NOTE]
>Sometimes you may need to run things as `sudo` to get them to work. using `sudo` may also give a different result.


