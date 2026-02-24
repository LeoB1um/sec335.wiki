
# Introduction
This week was more so an introduction to the course more than anything. It mostly went over the syllabus and expectations for this class. Despite that we did get a basic assignment that did introduce us to some tools, as well as basic information for what Penetration testing actually is. Really it is quite interesting, once you get into what Ethical hacking is, on just how much paperwork you actually have to do and how strict the rules you have to follow are to maintain integrity.

# What is Penetration Testing 

Penetration testing (Pentesting) is an authorized, simulated cyberattack on a system, network, or application to identify critical weaknesses and vulnerabilities that a bad actor could exploit. This is done by a licensed professional and is used as a proactive security exercise which mimics real-world attacks. The end goal of a pentest is to evaluate, test, and improve an organization's defense posture. It is also a position which relies heavily on rules, paperwork, team efforts, and authorization, since without the proper permissions you are just a regular hacker (very arrest-able).

# Types of pentesting 
## Black Box
Black box penetration testing is an authorized, simulated cyberattack where testers have know knowledge about the systems they are testing. This Emulating real-world, unprivileged attackers.

    Pros: Tester does not need to know programming; tests are conducted from a user perspective.
    Cons: Redundant tests can occur, it cannot test specific code paths, and has a dependence on specifications.


## White Box
White box testing, or structural testing, is a software verification method where testers examine the internal code, logic, and structure of an application. Here a tester has full access to the code base and is able to parse through it to find exploits.

    Pros: Enables code optimization and thorough testing of all internal paths.
    Cons: Time-consuming, requires high programming expertise, and very expensive.


# Tools
This is a basic section giving an overview of the tools that we used for this week and what they do

### theHarvester 
theHarvester is a tool that allows the passive reconnaissance of a target, gathering information on `emails addresses` and `subdomains` related to the target. Its great for the early stages of reconnaissance.

### Netcraft
Netcraft is a website that allows you to generate a report on any site that is publicly available. 

It will give you an overview of a sites:
- Background
- Network
- IP Geolocation
- SSL/TLS
- Sender Policy Framework
- DMARC
- Web Trackers
- Site Technology

The one thing you have to keep in mind is that you need to go to a subdomain (`sitereport.netcraft.com`) to access this rather than the regular webpage.

### Metagoofil 
Metagoofil is a google scraper that automates finding files based on a specific target and file type and downloads them for you. This allows you to run an Exiftool on the found results (if you get any) letting you get Metadata on your target. 

When in doubt you could always go back to google dorking, but google has begun cracking down on how much info they scrape on sites.

> [!NOTE]
> This tool can be broken due to how frequently google patches its API
