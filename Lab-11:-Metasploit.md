# Introduction
Metasploit is the world’s most widely used open-source penetration testing framework, enabling security professionals to find, exploit, and validate vulnerabilities in systems. Its built on exploits that are both found by the parent company Rapid7 and exploits that other people find and upload to the internet as CVEs. Rapid7 does actually sort through the CVEs so it may be possible that the most recent exploit is not immediately on metasploit, but they generally update it weekly. 

# The Metasploit process

The first step is to get information on the target. You as the tester need to figure out what the target is vulnerable too. Once you find a CVE or exploit that the target is vulnerable too. You can then check if that exploit is in metasploit by opening the console with `mfsconsole` and then using the `search` feature. You can search the full CVE code like `search CVE-2026-35616` and see if metasploit has a package for it. <br>
Examples of search formatting:<br>
<img width="360" height="83" alt="{5C1BBEF1-878D-47DA-849D-00D2CA4F3354}" src="https://github.com/user-attachments/assets/f359bb3b-2adb-4acc-97b5-31f4baa6b4c9" />

Searching for an actual CVE: <br>
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/1a950e12-af0b-4a62-8945-799e9dea60c3" />

To actually use a package you need to run `use` and the path to the package, which you should have after running `search`. 

<img width="376" height="28" alt="{05EFB103-BDB0-4245-B4B0-CE6B80E80B58}" src="https://github.com/user-attachments/assets/37f8f7bc-89f3-4b94-bb8b-283f882d1d8c" />

Once you select a package, you will generally always have to set the following variables: 

- `RHOSTS`: The IP address or range of the target(s).
- `RPORT`: The specific port the target service is running on (e.g., 445 for SMB).
- `LHOST`: Your own IP address (where the target should send the connection back to).
- `LPORT`: The port on your machine that will listen for that connection.

But every package is different, so use a combination of research and using the `options` menu in metasploit to see what variables you can set per package and what variables you need to set. You can also use `options` to check what variables you have already set.

Seeing options:<br>
<img width="939" height="529" alt="image" src="https://github.com/user-attachments/assets/f73d1200-b89a-47f7-ad62-9e2884a09ee9" />

Setting options:<br>
<img width="814" height="480" alt="image" src="https://github.com/user-attachments/assets/84c3f07d-f87e-4457-acf1-927f9c360644" />

After this its game on to try and do a privilege escalation and/or open a more permanent backdoor. Unless your doing a pentest. Then maybe don't.

# Reflection
Compared to making your own shell using metasploit is a much faster way from the search to hack pipeline because you can easily test things that other people have found without having to make your own payload from scratch. Way faster too. Metasploit also contains its own rating system for how effective a exploit is. Its also really modular and has a bunch of tools you can use for post-exploitation procedures.

Metasploit may not be as quiet as making your own hack. Since it uses public information, the exploit that you use may have a known signature so AVs may be able to detect it. If you write your own exploit it may end up being more effective and quiet because it could be a zero-day, something nobody knows about. Also just as a small thing, the Metasploit shell doesn't allow tab complete and up arrow history. At least not with the exploits I used. Not a deal breaker but just a bit annoying compared to the custom shells I've used so far and something you have to get used too.. 