# 2.1 Analyzing a Cyber Attack
- Cybercriminals use many different types of malicious software named as "Malware" to carry out their activities. 
- Malicious code used to steal data, bypass access controls, or harm/compromise systems
- Knowing its types and spread methods is key to containment and removal

## Types of Malware
### Spyware
- Designed to track and spy on you
- Monitors online activity and logs every keystroke to capture sensitive data, such as online banking details; passwords etc.
- Modifies device security settings
- Often comes with legitimate software or Trojan horses

### Adware
- Installed with some versions of software & often comes with spyware
- Automatically delivers advertisements to a user, most often in a web browser as constant pop-up ads on the screen

### Backdoor
- Gain unauthorized access by bypassing normal authentication procedures
- Remote access to resources within an application and issue remote system commands
- Works in the background and is difficult to detect

### Ransomware
- Holds a computer system or its data captive until payment is made
- Encrypts data so you cannot access it
- Some versions exploit specific system vulnerabilities to lock the system
- Often spread through phishing emails with malicious attachments or through software vulnerabilities

### Scareware
- Uses scare tactics to trick you into running a specific program
- Pop-up windows that look like OS warnings claim your system is at risk
- Running the program infects your system with malware

### Rootkit
- Modifies the OS to create a backdoor for remote access
- Exploits vulnerabilities for privilege escalation and modifies system files
- Hides by forensics and monitoring tools, making it very hard to detect
- Usually requires wiping the computer and reinstalling software

### Virus
- Replicates by inserting its code into executable files
- Usually needs end-user interaction to activate or set to trigger on a date/time
- Can be harmless (displays an image) or destructive (modifies or deletes data)
- Can mutate to avoid detection
- Spreads via USB drives, optical disks, network shares, or email

### Trojan
- Carries out malicious operations by masking its true intent
- Appears legitimate but is very dangerous
- Exploits user privileges
- Most often found in image files, audio files, or games
- Does not self-replicate; acts as a decoy to sneak malicious software past users

### Worm
- Replicates itself to spread from one computer to another
- Runs by itself; does not need a host program like a virus
- Needs no user participation after the initial infection
- Spreads very quickly over the network
- Shares three patterns: exploits system vulnerabilities, propagates itself, and carries malicious code (payload)
- Example: Code Red (2001) infected over 300,000 servers in 19 hours


### Symptoms of Malware
Regardless of the type of malware that infects a system have some common symptoms to look out for. These include:
- Increased CPU usage, which slows the device
- Frequent freezing or crashing
- Slower web browsing
- Unexplained network connection problems
- Modified or deleted files
- Unknown files, programs, or desktop icons
- Unknown processes running
- Programs turning off or reconfiguring themselves
- Emails sent without your knowledge or consent

# 2.2 Methods of Infiltration

## Social Engineering
- Manipulates people into performing actions or divulging confidential information
- Exploits willingness to help and personal weaknesses
- Example: an attacker calls an authorized employee with an urgent problem that requires immediate network access
- Appeals to vanity or greed, or invokes authority through name-dropping

### Pretexting
- A caller lies to get private data
- Example: pretends to need your personal or financial data to confirm your identity

### Tailgating
- An attacker quickly follows an authorized person into a secure physical location

### Quid Pro Quo
- An attacker asks for personal information in exchange for something, such as a free gift

## Denial-of-Service (DoS) Attack
- A network attack that is simple to carry out, even for an unskilled attacker
- Interrupts network service to users, devices, or applications
- Considered as a major risk
- Cause significant loss of time and money

### Distributed DoS (DDoS) Attack
- Similar to a DoS attack, but comes from multiple coordinated sources
- Attacker builds a botnet of infected hosts called zombies, controlled by handler systems
- Zombies constantly scan and infect more hosts, creating more zombies
- When ready, the attacker instructs the handler systems to launch a DDoS attack

## Botnet
- A bot computer is infected by visiting an unsafe website or opening an infected email attachment or media file
- A botnet is a group of bots connected through the internet, controlled by a malicious individual or group
- Can have tens or hundreds of thousands of bots, usually controlled through a command and control server
- Bots can distribute malware, launch DDoS attacks, send spam email, or run brute-force password attacks
- Cybercriminals often rent botnets to third parties for malicious purposes
- Organizations such as Cisco force network activity through botnet traffic filters to identify botnet locations

### How the Cisco Botnet Filter Works ?
1. Infected bots try to communicate with a command and control host on the internet
2. The Cisco Firewall botnet filter detects traffic from devices infected with botnet code
3. The cloud-based Cisco Security Intelligence Operations (SIO) service pushes updated filters to the firewall to match traffic from new known botnets
4. Alerts notify Cisco's internal security team about infected devices generating malicious traffic, so they can prevent, mitigate, and remedy the infection


## On-Path Attack
- Intercepts or modifies communications between two devices (e.g., a web browser and a web server)
- Goal: collect information or impersonate one of the devices
- Also called a man-in-the-middle attack or man-in-the-mobile attack

### Man-in-the-Middle (MitM) Attack
- Cybercriminal takes control of a device without the user's knowledge
- Intercepts and captures user information before it reaches its intended destination
- Often used to steal financial information
- Many types of malware have MitM capabilities

### Man-in-the-Mobile (MitMo)
- A variation of MitM that takes control of a user's mobile device
- Infected device is instructed to send user-sensitive information to attackers
- Example: ZeuS malware quietly captures two-step verification SMS messages

## SEO Poisoning
- Search engine optimization (SEO) improves a website so it appears higher in search engine results
- SEO poisoning abuses this process to push malicious sites into search results
- Search engines such as Google rank web pages by how relevant their content is to a search query
- Attackers abuse popular search terms and use SEO to push malicious sites higher in search results
- Goal: increase traffic to malicious sites that host malware or attempt social engineering

## Wi-Fi Password Cracking
- Brute-force attack: tests possible password combinations to guess a password
- Network sniffing: listens in and captures packets to find unencrypted passwords
- Encrypted passwords may still be revealed using a password cracking tool

## Password Attacks
- Username and password are the most popular way to authenticate to a website
- Uncovering a password gives cybercriminals easy access to valuable information

### Password Spraying
- Tries a few common passwords across many accounts
- Example: uses "Password123" with many usernames, then tries "qwerty" with the same accounts
- Avoids frequent account lockouts, so the attacker stays undetected
### Dictionary Attacks
- Systematically tries every word in a dictionary or list of common words as a password
- Goal: break into a password-protected account
### Brute-Force Attacks
- Simplest and most common way to access a password-protected site
- Tries all possible combinations of letters, numbers, and symbols until the right password is found

### Rainbow Attacks
- Passwords are stored as hashed values (numerical values that uniquely identify data), not plain text
- A rainbow table is a large dictionary of precomputed hashes and the passwords they came from
- Unlike brute-force attacks, which calculate each hash, rainbow attacks compare the hash against the table
- A match reveals the password used to create the hash

### Traffic Interception
- Unencrypted (plain text) passwords can be read by humans and machines that intercept communications
- A password stored in clear, readable text can be read by anyone with access to the account or device, authorized or not

## Cracking Times
- Brute-force attacks try combinations until one matches
- Attackers often use a word-list file (a text file of dictionary words)
- Tools such as Ophcrack, L0phtCrack, THC Hydra, RainbowCrack, and Medusa try each word and common combinations
- Complex passwords take much longer to guess

## Advanced Persistent Threats (APTs)
- Multi-phase, long-term, stealthy, and advanced operation against a specific target
- Individual attackers usually lack the skill, resources, or persistence to carry out APTs
- Well-funded; typically targets organizations or nations for business or political reasons
- Main purpose: deploy customized malware on one or more target systems and remain undetected

# 2.3 Security Vulnerability and Exploits
- A security vulnerability is any software or hardware defect
- An exploit is a program written to take advantage of a known vulnerability
- Attackers use an exploit to gain access to a system, its data, or a specific resource

### Hardware Vulnerabilities
- Usually result from hardware design flaws
- Example: RAM consists of closely packed capacitors (components that hold an electrical charge)
- Changes to one capacitor can influence neighboring capacitors
- Rowhammer exploit: repeatedly accessing (hammering) a row of memory triggers electrical interference that corrupts stored data

### Meltdown and Spectre
- Hardware flaws found by Google researchers, affecting almost all CPUs since 1995
- Meltdown: lets attackers read all memory on a system
- Spectre: lets attackers read data used by other applications
- Attacks can run repeatedly with little risk of crashing the system
- Mostly used in highly targeted attacks
- Everyday users are protected by antivirus software and good physical security

### Software Vulnerabilities
- Usually introduced by errors in operating system or application code
### SYNful Knock (2015)
- Vulnerability found in Cisco Internetwork Operating System (IOS)
- Lets attackers take control of enterprise-grade routers (e.g., legacy Cisco ISR routers)
- Attackers monitor all network communication and infect other network devices
- Introduced when an altered IOS version was installed on the routers
- Prevention: verify the integrity of downloaded IOS images and limit physical access to authorized personnel only

### Software Vulnerabilities Categories

### Buffer Overflow
- Data is written beyond the limits of a buffer (memory area allocated to an application)
- Attacker can access memory used by other processes
- Can cause a system crash, data compromise, or privilege escalation

### Non-Validated Input
- Programs receive input that may contain malicious content designed to force unintended behavior
- Example: a malicious user crafts an image file with invalid dimensions, forcing the program to allocate buffers of wrong sizes

### Race Conditions
- Output depends on events happening in a specific order or at a specific time
- Becomes a vulnerability when events do not occur in the correct order or at the proper time

### Weaknesses in Security Practices
- Protect systems and data with authentication, authorization, and encryption
- Use security techniques and libraries that are already created, tested, and verified
- Do not create your own security algorithms, as they likely introduce new vulnerabilities

### Access Control Problems
- Access control decides who can do what, from physical equipment access to file read or change permissions
- Improper access controls create many security vulnerabilities
- With physical access, an attacker can bypass the operating system and read data directly from the disk
- Protect equipment by restricting physical access and using encryption

### Software Updates
- Goal: stay current and avoid exploitation of vulnerabilities
- Microsoft, Apple, and other OS producers release patches and updates almost every day
- Browsers, mobile apps, and web servers are also updated by their organizations
- New vulnerabilities are discovered regularly, even after patching
- Organizations use third-party security researchers or their own penetration testing teams to find and patch vulnerabilities before exploitation
- Example: Google's Project Zero, a permanent team that finds software vulnerabilities ([Google security research](https://bugs.chromium.org/p/project-zero/issues/list?can=1&redir=1))

  
# 2.4 The Cybersecurity Landscape
### Cryptocurrency
- Digital money used to buy goods and services, secured by strong encryption
- Banks, governments, and companies such as Microsoft and AT&T are adopting it
  
### How It Works
- Owners keep their money in encrypted virtual wallets
- Each transaction is recorded in a decentralized electronic ledger (blockchain)
- Transactions offer a degree of anonymity and are self-managed, without third parties such as central banks or governments

### Mining
- Approximately every ten minutes, special computers collect the latest transaction data
- They turn the transactions into mathematical puzzles to maintain confidentiality
- Miners use high-end PCs to solve the puzzles and verify transactions
- The verification process is technical and highly complex

### Completing a Transaction
- Once verified, the ledger is updated
- The updated ledger is copied and sent worldwide to everyone in the blockchain network

## Cryptojacking
- An emerging threat that hides on a computer, phone, tablet, laptop, or server
- Uses the device's resources to mine cryptocurrency without the user's consent or knowledge
- Many victims do not know they were hacked until it is too late

# 2.5 Quiz
- 8 MCQ Questions
