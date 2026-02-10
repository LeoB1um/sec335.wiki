## Week 1
- [[Week 1: Humble Beginnings]]

## Week 2

This week came as a bit of a kick to the gut for me. I saw the amount of stuff I had to do and kinda woke up. Additionally I definitely had a bit of a roadblock since I was kinda overwhelmed with the amount of deliverables per assignment. But in the end I think I was just overthinking it. 

Overall this week had us doing initial recon on actual hosts now using things like `nmap` and doing some top level port scanning and understanding what to lookout for.

- [[Week 2.1: Host Discovery]]
- [[Week 2.2: Port Scanning]]

## Week 3
This week I learned about DNS enumeration, what it does and why it's important. Its interesting to think about how everything can be used to find a vulnerability in a system. Before this I wouldn't have thought that you could use DNS as a way to find viable entry points into a network. But I also suppose I never though about just how much information DNS actually contains on you/your network.

I also learned about some new flags for `nmap` which you can find in the week 3.1 wiki page below. Out of all of them though my favorite has to be the fact that you can do parallel scans by just giving `nmap` a range of ips with `CIDR`. When I wrote `nmapDNS.sh` I was trying to figure out how to speed up the scan but was not able too. I couldn't figure out how to get the scan to do each individual scan faster than 2 seconds. But being able to send a whole range of IPs at the same time, *Muah* chefs kiss. I also used `nslookup` here, which ended up being a bit slower than `nmap`, but its also probably functioning in a different way that may allow it to function in places where `nmap` may not. The last command we used was `dig`. To be honest, I'm still not too sure on what `dig` actually does, but I'm gonna find out. 

- [[Week 3.1: DNS Enumeration]]
- [Week 3.1: Code](https://github.com/LeoB1um/sec335/tree/main/week03/3.1)

## Week 4
Gosh I'm tired. For this week I still don't really understand hydra and how it works. Im curious on the different options it has and what other functionality it has. I also think I need to touch up on grep since that was my downfall on this particular assignment. 

I also want to look more into shellshock. It was more so that I just used it rather than learned how to use it. I'm not really sure how to describe the feeling. 

I do find it interesting how something can look so complicated but then can be so simple at the same time. 

- [[Week 4.1: Cupcake Exploitation]]