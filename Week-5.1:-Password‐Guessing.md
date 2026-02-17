# cewl
cewl or Custom Wordlist Generator is a cli security tool designed for reconnaissance and password auditing. It crawls (or "spiders") a target website up to a specified depth to collect unique words. It also has a bunch of flags which I completely ignored for this. 

The command I used for this was

- `cewl http://10.0.5.21/<name> > name.txt`
  - `<name>` being the specific LoTR character 

I found the output of this more manageable since when you use the built in file output it adds a column of numbers to your output file which I didn't want. 

However there are a ton of useful `cewl` flags which can be found by running `cewl --help`

# dirb 
`dirb` is a cli web content scanner used by security professionals and ethical hackers to conduct web application audits by bruteforceing directory paths. It does this by HTTP response codes.


# rsmangler
`rsmangler` is a cli tool designed for penetration testers to take an existing wordlist and "mangle" it by applying common human password creation trends like:

- Leetspeak
- Using Dates & Years
- Names + Numbers
- Sequential Patterns
- Keyboard Walks
- Common Word + Simple Modification
- Repeated Characters
- Pop Culture References
- Language-Based Variations
- Symbol Substitution Pattern

I made a script to do this for me automatically based on the wordlist I created with `cewl` which you can find in my [week 5 code section](https://github.com/LeoB1um/sec335/tree/main/week05) (Its named automangle.bash)

I really only used the `-m` `-x` and `-f` flags.

- `-m`: minimum character count
- `-x`: maximum character count 
- `-f`: file input

I also want to say that you should probably always use these flags. Since I feel that if you don't it will probably make an impossibly long file that will never get you anywhere. Also there was a rule about only using 5 words max when making using rsmangler since I assume it takes parts of every word from the input file and mixes them all up with every other word in the file. 


# hydra
`hydra` is a fast, parallelized network login cracker used to test the security of remote authentication services. Now while it is fast, its not ligtning speed and I wish I knew a way to brute force ssh faster (for ethical purposes) ecause GOD one of them took around 140 hours. 

Here are all the passwords I found for reference (also because I was warned that they may show up later in the semester)

## Http accounts
<img width="80%" height="80%" alt="samhttp" src="https://github.com/user-attachments/assets/dd930204-53dc-47bf-b894-a61ef6478b6b" />
<img width="80%" height="80%" alt="bilbohttp" src="https://github.com/user-attachments/assets/22b40849-8035-4ba9-82cd-3b5f09c747a9" />
<img width="80%" height="80%" alt="frodohttp" src="https://github.com/user-attachments/assets/7690814d-212f-4571-974b-afc84f669080" />
<img width="80%" height="80%" alt="piphttp" src="https://github.com/user-attachments/assets/77941d03-f126-45ae-94e2-500b6b7ed04d" />

## ssh accounts
<img width="80%" height="80%" alt="samssh" src="https://github.com/user-attachments/assets/48cfe971-b9eb-4dee-9a86-382b819a4112" />
<img width="80%" height="80%" alt="bilbossh" src="https://github.com/user-attachments/assets/f9267410-13e1-4256-8511-b775b6196c98" />
<img width="80%" height="80%" alt="frodossh" src="https://github.com/user-attachments/assets/1bbde363-b809-4781-b00f-5773fd7bc138" />
<img width="80%" height="80%" alt="pipssh" src="https://github.com/user-attachments/assets/586b19f9-24aa-4c01-aa85-054183b05ef6" />

