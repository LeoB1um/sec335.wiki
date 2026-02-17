# Intro
This page is a small section about things we used during the 2 portscanning assignments, hence why there is a 2.2 and 2.3 directory in the week02 directory. So mainly nmap flags and how to enable RDP.

## Nmap Flags

### sudo nmap vs non-sudo nmap

So just really quick its important to know the differences between running `sudo nmap` and just `nmap` 


Essentially, `sudo nmap` does adds an invisible `-sS` flag, running a **half-open** scan. A Half-open scan is essentially nmap creating its own packets and interfacing with the NIC directly. This is quieter and not logged by ssh.

Additionally you **need** sudo to do a half-open scan as nmap requires **Raw Packet Access*.

When you don’t add sudo, `nmap` defaults to `-sT` which is a **full scan**. A **full scan** is a full TCP handshake and is using default system generated packets. This is much noisier and easier to detect.

### Flags

- `-p`
  - Selects which ports to scan. Can do a range, single, or multiple selected. 
    - Single: `<port>`
    - Multiple: `<port>,<port>,<port>`
    - Range: `<LowerPort>-<HigherPort>`

- `-n`
  - Disables DNS resolution. Helps speed up scans.

- `-vv`
  - Increases verbosity of output. Can be exchanged with `-v` for less info or `-vvv` for even more info

- `-sn`
  - Performs host discovery only. Ping Scan only, no ports are checked.

- `-A`
  - Enables aggressive scan features. It combines OS, versions, scripts, and traceroute scans into one flag.

- `-Pn`
  - Skips host discovery and assumes the host is up. Helpful when ping requests are blocked.

- `-sV`
  - Probes open ports to detect service versions. Nmap tries to figure out what services and versions are running on open ports.


## RDP on windows 10

To enable Remote Desktop on Windows 10,
go to Settings > System > Remote Desktop, toggle the switch to On, and click Confirm


## How to install and use freerdp
> using apt package manager

to install `freerdp` run
`sudo apt install freerdp3-x11`

to use freerdp you need to use the command 
`xfreerdp3 /u:[username] /p:password /v:[IP address]`


## Other interesting information that should probably be here
- `/dev/tcp`<br>
  - So essentially this is a nonexistent file/directory. It's a bash-ism that allows you to use bash to connect to a TCP port through a socket (i think thats right? I may have the words in the wrong order). But essentially this is just a bash way of opening a connection with that system you are calling with /IP/Port through dev. It seems fancy on the outside but is really simple. It's also a way to do portscans when you have no other tools available. 

I found this article on it: https://acc3ssp0int.com/2023/10/15/back-2-basics-dev-tcp/ 