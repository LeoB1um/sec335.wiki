# Loot
Username | Password | Service | System | IP
-- | -- | -- | -- | --
bilbo | Rivendell107 | HTTP-GET | Bios | 10.0.5.21
bilbo.baggins | Frodo2013 | SSH | Bios | 10.0.5.21
boromir | BoRomir2000Z | — | Bios | 10.0.5.21
frodo | 1Brandywine | HTTP-GET | Bios | 10.0.5.21
frodo.baggins | Strider2020 | SSH | Bios | 10.0.5.21
galadriel | galadrielarwen111 | — | Bios | 10.0.5.21
gandalf.grey | gandalfrockyou | — | Bios | 10.0.5.21
peregrin.took | 28Peregrin | SSH | Bios | 10.0.5.21
peregrin.took | 1Tookie | SSH | Pippin | 10.0.5.25
pippin | adminPippin | HTTP-GET | Bios | 10.0.5.21
root | palentir | SSH | Pippin | 10.0.5.25
samwise | RosieRosie | HTTP-GET | Bios | 10.0.5.21
samwise | SamwiseGamgee19 | SSH | Cupcake | 10.0.5.28
samwise.gamgee | Mallorn79 | SSH | Bios | 10.0.5.21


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

## Week 5
This week had us password cracking and for this weeks reflection we got a couple of guiding questions which I'm gonna answer here. 

- **Are your own passwords guessable?**
  - Starting with this, well yes and no. If you guess it, I don't care about that account, hence the lame password.
- **Are they repeated over multiple systems and services?**
  - Same with the first one. If I don't care, whats the point in coming up with a new password every time. But otherwise no.
- **Are they included in lists such as rockyou?**
  - With how I make passwords? I dunno. Guess and find out.
- **ow can you improve your password tradecraft?**
  - I could make my own language. Then I wouldn't be in any filters and it would be something unique to me and impossible to crack without bruteforceing while still making sense to me.
- **What are you doing right?**
  - Definitely length. I'm definitly above the danger line when it comes to password length. But also 2fa and password-less sign ins. Not relying only on passwords. 

- [[Week 5.1: Password‐Guessing]]
- [Week 5.1: Code](https://github.com/LeoB1um/sec335/tree/main/week05)

## Week 6
This lab was pretty straightforward with its explanation and execution. Here we learned about `hashcat` and `John the Ripper`, two password brute-forcers. Due to its simplicity I didn't experience any major roadblocks. Infact the bulk of this lab was mostly just waiting for hashcat and JtR to finish. The rest of it was just storing and sorting information that we collected. Although I did learn about the fact that stolen passwords in a database are referred to as loot which I found interesting. 

Personally my opinion on password generators and managers are as follows. I feel that with password generators you end up with something that could be reverse engineered if the password is supposed to be human readable or just rememberable, but otherwise its going to be some random string of characters, which will definitly be secure, but unless you're using a password manager then good luck remembering them. As for password managers, I feel opposed to using them since as long as your passwords are written down somewhere there is always the chance that they can be stolen. But I digress. Depending on what password manager you use it will be more secure. Anything from a .txt file to something like nordpass or protonpass which is objectively more secure. But I want to still advocate for just remembering your passwords somehow. I feel like creating complex passwords that you can remember is a skill that creates the most security. But that's honestly just my opinion.  

- [[Week 6.1: Password-Cracking]]

## Week 7
This week was a bit of a combination between a bunch of skills that we learned in the last couple of weeks of this class, as well as pulling skills from other classes. But for the most part it was a test on location information that could be usable for exploitation. 

Looking at the mistakes made by the System Admin there are a couple I would like to point out. The first and biggest flaw that made all of this possible was the fact that an insecure shell was running on port 21. If port 21 had been locked down, or even if the `anonymous` account wasn't enabled for the shell, none of what we did would have been possible. And then despite the rest of the server being vulnerable, this specific attack vector would not have been possible. 

The next thing I want to point out are the passwords in this lab. First is complexity. Both passwords are terrible. The first password `1Tookie` is below the old 8 character minimum and it is probably possible to just brute-force the password with no outside information in under 12 hours just with every possible character combination. It is dependent on hardware but not expensive hardware. The 2nd password: `palentir` is even worse. While on the surface it doesn't seem to share any relation with the user, it is still an 8 character password, and can also be brute-forced in under a day. But worse than that its all lowercase and its the name of a company. Overall terrible decision making on password choice. But there is also the fact that this SysAdmin suffers from password reuse. Using `1Tookie` as both the user password and the MariaDB password and using `palentir` as both the root password and as a user on the site.

Lastly, a smaller nitpick. The SysAdmin should not have root ssh enabled.

- [[Week 7.1: Exploiting Pippin]]
- [[Week 7.2: Webshells]]
- [Week 7: Code](https://github.com/LeoB1um/sec335/tree/main/week07)

## Week 8
#### Weevely
I feel like out of all the reverse shells I used for this lab, weevely seemed to be the most secure out of the box for the bad actor. While it is still obvious in the TCP stream its not easily detectable by just looking for people running commands. The one thing I will say is that the `-h` help flag that weevely uses is a bit lacking in my opinion. I did have to look up how to actually use weevely since its not intuitive from the get go. But other than the small hiccup at the beginning it was just as easy to use as the other webshells. 

For the reverse shell assignment, well it was also really straight forward. This week was a lot more, heres a thing, heres the command to use it, now it works. And that does make sense to me since this was the week before our break. Now one thing I am curious about is how to actually make these less detectable. As of right now, all the reverse shells leave a fairly obvious trace. While weevely does encrypt your actual commands it sill leaves its name in the TCP stream. The other webshells are even more obvious, just dumping your commands in plaintext in the TCP stream. So the one thing I want to dive a bit deeper into is A) just how easy is it to hide that, since its a dead giveaway and B) how does actually detect reverse shells if someone has made an effort to hide them.


- [[Week 8: Weevely and Webshells]]
- [Week 8: Code](https://github.com/LeoB1um/sec335/tree/main/week08))