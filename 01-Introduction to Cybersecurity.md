# 1.1 The World of Cybersecurity
## What is Cybersecurity?
- Ongoing efforts to protect individuals, organizations, governments from digital attacks by protecting networked systems & data
- Effort to protect from digital attack, unauthorized use
- Protect individuals, organizations, governments
- Involves networked systems & data

### What It Protects
| Who | What Is at Risk |
|---|---|
| Personal | Identity, data, computing devices |
| Organizational | Reputation, customer data, private data |
| Government | National security, economic stability, safety of citizens |

### Types of Identity
| Type | Examples |
|---|---|
| Offline identity | Name, age, address, personal details |
| Online identity | Username, email address, password |

## What should be Remembered for Username?
  - Not use full name, address, phone number
  - Email username (no)
  - No use of same username & password in different places, specially in financial accounts
  - No using of series of number/text that is used in password

## Your Data: Personal Data
| Category | Items |
|---|---|
| Basic Identity | Name<br> Social Security number<br> Driver License Number<br> Date and place of birth<br> Mother's maiden name etc|
| Personal Messages | Pictures and messages you exchange with friends and family |
| Health | Electronic Health Records (EHRs)/Clinical Data<br>&nbsp;&nbsp;&nbsp;Blood Pressure<br> &nbsp;&nbsp;&nbsp;Eyesight<br> &nbsp;&nbsp;&nbsp;Height, Weight<br> &nbsp;&nbsp;&nbsp;Previously Medication/Surgery|
| Education|Individualized Education Program (IEP) records<br> &nbsp;&nbsp;&nbsp; Academic Records, Achievements<br> &nbsp;&nbsp;&nbsp;Contact info, Attendance Records<br> &nbsp;&nbsp;&nbsp; Any special Education Data |
| Financial | Income and expenditure records<br> Tax records (paycheck, credit card statement, ratings, bank details) |

## How the Data is Shared?
- Doctor Appointment → Medical Data → Insurance Company (Billing Purpose)
- Store Discount/Loyalty Card → (Financial Data/Purchasing Behavior) → Marketing teams
## Smart Devices
  - Bank Statement / Bill Payment → Bank Website / Mobile Banking → Financial Data → Financial Profile made from shared data
  - Wearable Smartwatch / Fitness/Sleep Tracker → Health Data → Health Profile based on the data
## Identity Theft
  - Fake you by using all data in online.
  - 2015, American Airline hacked approx. (10,000) accounts, used stolen login credentials.
  - Using medical insurance → Fraud/Spam → Financial Loss;Fake/Manipulated Medical History
  - Bank info → Fake tax, Fake loan → Legal Case 
## Online Data Holder 
  - Internet Service Provider (ISP) → Online activity → Sell to advertisers
  - Advertisers → Targeted Advertising (Shopping Habits), govt. surveillance
  - Search engines & Social media → Phone, geolocation, religious belief → Specific Narrative Push. 
  - Website → cookies (track online activities)


# 1.2 Organizational Data

## Traditional Data
| Type | Details |
|---|---|
| Transactional data | Buying and selling details<br> Production activities<br> Information related to employment decisions |
| Intellectual property | Patents<br> Trademarks<br> New product plans |
| Financial data | Income statements<br> Balance sheets<br> Cash flow statements |

## Internet of Things (IoT) and Big Data
- Network of physical objects (sensors, thermostats, etc.)
- Connected to the internet
- Collect and share data
- Cloud helps to store data
- The whole cycle creates a new field: Big Data

# The McCumber Cube
## Overview
- John McCumber (1991)
- A model framework to establish information security initiatives for organizations
- 3-dimension security model
  - The foundational principles for protecting information systems
  - The protection of information of each possible state
  - The security measures used to protect the data

## The Foundation
| Principle | Definition | Methods |
|---|---|---|
| Confidentiality | Rules to prevent sensitive information/data from unauthorized access | - Data encryption<br>- Identity proofing<br>- Two factor authentication (TFA) |
| Integrity | Protection from accidental or intentional modification of information | - Hash function / checksum |
| Availability | Maintain authorized access and block unauthorized access | Maintenance of hardware & equipment; update operating system & software |

## The Protection
| State | Definition |
|---|---|
| Processing | Data is used actively in a system during an operation (read/write); update a data in database |
| Storage | Data stored in memory/permanent device (SSD/HDD/USB) |
| Transmission | Data travelling between information systems |

## The Security Measures Used
- Awareness, Training, Education: An authorized organization ensures its users/employees are knowledgeable about security threats and action for protection
- Technology: Hardware and software based solutions to protect data and provide continuous monitoring and scanning
  - Firewall: Monitors and filters network traffic.
  - Antivirus: Detects, blocks, and removes malicious software.
  - IDS: Detects suspicious network activities.
  - VPN: Encrypts network connections and protects data.
  - Encryption: Converts information into unreadable formats.
  - Access Control: Restricts unauthorized system access.
  - MFA: Adds additional layers of authentication.
  - WAF: Protects web applications from malicious traffic.
  - EDR: Monitors endpoints and detects security threats.
  - SIEM: Collects and analyzes security event logs.
  - DLP: Prevents unauthorized sharing of sensitive information.
  - Proxy Server: Filters and controls network requests.
  - Sandboxing: Isolates suspicious files and applications.
  - NAC: Controls devices accessing organizational networks.
  
## Policy and Procedure
- Foundational administrative control of an organization to manage security
  - Incident response plan
  - Best practices guidelines

![The McCumber Cube](<The McCumber Cube .png>)

## Real-Life Events
1. Elite gaming brand RAZER (August 2020) 
  - 100,000 customer details exposed
  - Misconfigured cloud cluster led to data leak and infrastructure segment exposure
  - 3 weeks to contamination
- cloud cluster (a group of linked servers providing data storage, databases, networking, and software through the Internet)


## The Persirai Botnet [2017]
- IoT devices (Internet of Things)
- 1,000 IP camera models targeted
- 122,000 cameras hijacked
- Attackers used Distributed Denial-of-Service (DDoS) attacks
  - Injected a command that forced cameras to connect to a site to download and install malware
  - Accessed open ports because owners were unaware of the risk
  - Malware deleted itself to avoid detection after execution

## Distributed Denial-of-Service (DDoS)
- Multiple infected devices with malware flood the resources of a targeted system

## Equifax Data Breach [2017]
- Credit reporting agency based in the US
- Attackers exploited a vulnerability in its web application
- Attackers gained access to sensitive personal data
- Equifax created a dedicated website with a security flaw
  - Flaw: Equifax used a new domain name instead of an equifax.com subdomain
  - Cybercriminals used the unauthorized website to create a clone and trick customers into providing personal information

![Cybersecurity_Case_Studies](<Cybersecurity_Case_Studies.png>)

# 1.3 LAB-1
## Consequences of a Security Breach

### Reputational Damage
- Adversely affected by the breach, the customers must be notified
- Customers may seek compensation
- Customers may turn to a more reliable or secure competitor
- Employees may choose to leave after a scandal

## Vandalism
- Post untrue information
- Small edits to necessary info (tampering)
- Damage credibility

## Data Breach
- Sensitive personal data is stolen
- Cybercriminals make the data public or exploit it
- They steal money or identity from individuals

## Financial Impact
- Suspend online activities by taking down digital identity like website, page, app, etc.
- Company growth and expansion gets slower
- Large fines or penalties

## Intellectual Loss
- Hackers can access confidential documents, trade secrets, and intellectual property
- Seriously harm the organization's competitiveness

Lab_1:[m1-lab-what-was-taken-filled.pdf](m1-lab-what-was-taken-filled.pdf)

## 1.4 Cyber Attackers
- Individuals or groups exploit vulnerabilities
- Motive: personal or financial gain
- Targets: credit cards, products, medical data, login credentials, security data, etc.

## Types of Attackers
### Amateurs (1990s)
- Also called script kiddies
- Inexperienced hackers
- Use existing tools without understanding how the tools work
- Some are curious, and some want to cause harm
- Basic tool usage can still have devastating results

### Hackers
- Break into computer systems or networks
- Classified as white, gray, or black hat

#### White Hat Hackers
- Break in to find weaknesses and improve security
- Work with prior permission
- Report results to the owner

#### Gray Hat Hackers
- Break into systems to find vulnerabilities
- Report findings to the owner only if it suits their agenda
- May publish vulnerabilities on the internet

#### Black Hat Hackers
- Exploit systems or networks
- Use weaknesses for financial, personal, or geopolitical agenda

### Organized Hackers
- Groups of cybercriminals, hacktivists, terrorists, and state-sponsored hackers
- Highly skilled
- Offer cybercrime as a service

#### Hacktivists
- Make political statements about what they care about
- Raise awareness about their interests

#### State-Sponsored Attackers
- Gather intelligence or commit sabotage for the government
- Trained well by the government
- Focus on specific goals that benefit the government

![Types of Attackers](<Types of Attackers .png>)

## Internal and External Threats
### Internal Threats
Accidental or intentional actions by employees, trusted persons, or contracted staff.
- Mishandle confidential data
- Connect malicious USB or media drive into the organization's system
- Click malicious links, websites, or emails
- Misconfigure the infrastructure or internal servers

### External Threats
Amateur or skilled attackers outside the organization.
- Exploit vulnerabilities
- Gain unauthorized access
- Use social engineering to gain access to internal sensitive data


# 1.5 Cyberwarfare
- Use of technology to penetrate and attack another nation's computer systems and networks
- Goal: cause damage or disrupt services; gain advantage over adversaries (nations or competitors)
- Example: 1.Shutting down a power grid;
           2.Disrupting factories and critical manufacturing operations;
           3.Manipulating water treatment systems;
           4.Disrupting online banking and financial transactions.
### Real-Life Examples
- Example: damaging nuclear centrifuges (Stuxnet, 2010)
- Example: spreading malware worldwide (NotPetya, 2017)
- Example: switching off electricity in Ukraine (2015)

## How Cyberwarfare is used?
### Gather Compromised Information and/or Defense Secrets
- Steal defense secrets and technology information to close industrial and military gaps
- Use compromised sensitive data to blackmail personnel in a foreign government

### To Impact Another Nation's Infrastructure
- A nation continuously invades another nation's infrastructure to cause disruption and chaos
- Example: a cyber attack shuts down a major city's power grid
- Consequences:
  - Roads become congested
  - Exchange of goods and services halts
  - Patients cannot get emergency care
  - Internet access is interrupted
- Impact: severe disruption to the everyday life of ordinary citizens

## Impact of Cyberwarfare
- Destabilizes a nation
- Disrupts its commerce
- Causes citizens to lose faith and confidence in their government
- Attacker never needs to physically enter the targeted country

### Why It Matters
- Cyberwarfare is a very serious issue with potentially devastating consequences
- Attacks are becoming more widespread
- Nations and governments need cybersecurity professionals to protect citizens and infrastructure


# 1.6 Quiz
  - 10 MCQ Questions
  
