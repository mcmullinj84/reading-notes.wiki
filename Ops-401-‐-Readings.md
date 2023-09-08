# Growth Mindset Readings

[Reading 1](https://web.archive.org/web/20160616225417/http://www.happybearsoftware.com/upgrade-your-technical-skills-with-deliberate-practice) 

[Video 1](https://web.archive.org/web/20160616225417/http://www.happybearsoftware.com/upgrade-your-technical-skills-with-deliberate-practice) 

[Video 2](https://www.ted.com/talks/angela_lee_duckworth_grit_the_power_of_passion_and_perseverance) 

[Video 3](https://www.ted.com/talks/alain_de_botton_a_kinder_gentler_philosophy_of_success) 

[Emotional Intelligence Survey](https://web.archive.org/web/20160616225417/http://www.happybearsoftware.com/upgrade-your-technical-skills-with-deliberate-practice)

[Bias Self-Assessment Survey](https://codefellows.github.io/common_curriculum/career_coaching/301/bias-assessment.html)



# Read: Class 01

[Reading 1](https://www.vendr.com/blog/soc-2-compliance-guide) 

**Why This Matters:** SOC2 is a framework that prioritizes security, availability, processing integrity, confidentiality, and privacy. It establishes trust with potential customers.

1. How would you convince your future company to pursue SOC2 compliance?

* I would frame SOC2 compliance as a prerequisite for gaining customer trust in the business.

2. What are the five SOC2 Trust Principles?

> Security - The foundational security principle, common to all audits.

> ‍Confidentiality - Protection from unauthorized disclosure of sensitive data.

> ‍Availability - Protection that systems or data will be available as agreed or required.

> ‍Integrity - Protection that systems or data are not changed in an unauthorized manner.

> ‍Privacy - The use, collection, retention, disclosure, and disposal of personal information is protected.

3. How would your explain the three levels of the SOC2 pyramid in an analogy your friends or former colleagues would understand?

* The foundation of the SOC2 pyramid is kind of like preparing a meal. The foundation (Policies) is the recipe you are following and the ingredients you decide to use. 

* The next level (Procedures) are the execution of cooking the meal, using the right techniques to correctly prepare the meal, safely and with maximum flavor.

* Finally the last level of the pyramid (Proof) is the presentation of the dishes, everyone should be able to see the techniques and ingredients involved in making the dish in case they have allergies or certain sensitivities. 
![image](https://github.com/mcmullinj84/reading-notes/assets/130166608/726fb2d8-7a58-4dac-8cb0-5de9cedf72de)

* Image source: https://www.vendr.com/blog/soc-2-compliance-guide 


## Things I want to know more about:

What are alternatives to Blissfully for vendor management/risk mitigation.

# Read: Class 02

[Reading 1](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

Why This Matters:

1. Explain the levels of abstraction in AWS to someone without a technical background.

* Layers of abstraction are like different layers of a dream. Being awake in reality is like a bare metal server that you can touch. Being in a dream is like a VM, it has the functionality of a real computer, but it is all virtualized. Further levels are abstraction are like being in dream within a dream, further separated from the physical computers that execute functions. 

2. What are the control plane and data plane responsible for in container abstraction?

* A control plane exposes the API and interfaces, it is also known as the container orchestration layer.

* A data plane is responsible for providing memory capacity in the form of CPU/memory/storage. ECS hosts containers control plane.
3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

* It allows a single function to run instead of an entire OS/software. It is the most abstracted service available.

## Things I want to know more about

# Read: Class 03

[Reading 1](https://resources.infosecinstitute.com/certification/security-risk-management/)

Why This Matters: CIA triad is how we should evaluate any system for security.

1. Consider a bank ATM that allows users to access bank account balances. What measures can the ATM incorporate to cover the principles of the CIA triad?

* Confidentiality - do not allow users of an ATM to see previous transactions of other users. Incentivize the use of emailed receipts so critical data is not accidently exposed in the form of printed receipts left behind.

* Integrity - Encrypt all account information requests so that any attempt at packet sniffing between the ATM and banking computers does not result in any usable data. Maintain logs of all data access.

* Availability - Users can have 24/7 access to their funds at the ATM if properly authenticated by using a card and associated PIN. Implementing MFA would harden this system further.

2. Name three best practices that support the CIA triad.

> * Least privilege: Allowing users to have only the required access to do their jobs.

> * Separation of duties: Prevents any one person from becoming too powerful within an organization. This policy also provides singleness of focus. For instance, a network administrator who is concerned with providing users access to resources should never be the security administrator. This policy also helps prevent collusion as there are many individuals with discrete capabilities. Separation of duties is a preventative control. 

> * Mandatory vacations: Prevents an operator from having exclusive use of a system.  Periodically, that individual is forced to take a vacation and relegate control of the system to someone else. This policy is a detective control.

3. What are the three stages of the risk management lifecycle? What is each stage’s main goal or objective?

> Risk assessment: Categorize, classify and evaluate assets, as well as identify threats and vulnerabilities

> Risk analysis: Both qualitative and quantitative

> Risk mitigation/response: Includes reducing or avoiding risk, transferring risk, and accepting or rejecting risk

## Things I want to know more about

How does CISSP differ from Sec+ certification

# Read: Class 04

[Reading 1](https://www.ibm.com/topics/cis-benchmarks)

Why This Matters: CIS benefits are best practices for configuring IT systems and can save lots of time doing research

What are three benefits of following CIS Benchmarks?

* They comply with data privacy regulatory frameworks, it represents global lessons learned from IT/cybersecurity professionals, and provide templates for different sized businesses.

What are the seven core categories of CIS Benchmarks?

`1. Operating systems benchmarks`

`2. Server software benchmarks`

`3. Cloud provider benchmarks`

`4. Mobile device benchmarks`

`5. Network device benchmarks`

`6. Desktop software benchmarks `

`7. Multi-function print device benchmarks`

How would you convince your manager that applying CIS Benchmarks could fast-track your organization’s compliance?

* It would decrease the amount of time needed to research solutions for our organization. The CIS benchmarks closely follow NIST frameworks as well as HIPPA. 


## Things I want to know more about

How often are the benchmarks reviewed and updated?

# Read: Class 06

[Reading 1](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)
[Reading 2](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

Why This Matters: The CIA triad is an important lens through which to evaluate a network's security and functionality.

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

* Confidentiality - Encrypting data using OpenPGP to achieve disk-level encryption and SSL for all transmitted data.

* Integrity - Utilize the hash functions already built into FTPS and HTTPS.

* Availability -  I would set-up a fail-over server configured to take over if/when the primary file server goes down. The fail-over server would conduct full-backups every week and incremental backups on a daily basis so the loss of data is mitigated.

2. Explain how hashing verifies data integrity using non-technical terms.

* Hashing is like a seal on a food product that customers can inspect prior to eating the food. The seal (like a hash value) is easy to identify when it has been manipulated or is in pristine condition. 

3. How is hashing and encryption different?

* Encryption seeks to keep data confidential where as hashing seeks to show whether the data has been changed or not.

## Things I want to know more about

What is the current industry standard for end-to-end encryption.

# Read: Class 07

[Reading 1](https://www.digitalguardian.com/blog/data-protection-data-in-transit-vs-data-at-rest)

Why This Matters: Data at rest and Data in transit have different security implications and tools to protect them.

1. From your day to day computer use, provide examples of when data is at rest and when it is in transit.

* Data at rest is all the documents and pictures on my SSD, they are waiting for me to access them later. Data in transit is when I send an email or upload a file to Google Drive.

2. Explain the role data encryption with regards to the CIA triad.

* Data encryption applies to the confidentiality of the CIA triad. Making sure that data is not being viewed by outside parties.

## Things I want to know more about

# Read: Class 08

[Reading 1](https://www.digitalguardian.com/blog/what-data-loss-prevention-dlp-definition-data-loss-prevention)

Why This Matters: Data Loss Prevention is a key part of being a security analyst

1. How would you convince your organization about the importance of implementing a DLP solution?

* I would highlight statistics on the rising number of data breaches, the potential financial and legal consequences of non-compliance, and real-world examples of organizations like Microsoft that suffered reputational damage due to data leaks.

2. How would you explain the three main use cases for DLP to friends or family?

*  PII Protection - Social Security numbers, credit cards, other personal data can all be used by criminals to impersonate someone and make illegitimate purchases.\

* IP Protection - People and companies spend years to research and develop new technologies and solutions to problems, however if this information is not properly secured, it could be taken by a cyber criminal in mere minutes.

* Data Visibility - Monitoring user's activity on a network/system can reveal patterns and potentially malicious behavior.

## Things I want to know more about

Will the US adopt nation-wide data protection laws similar to GDPR?

# Read: Class 09

[Reading 1](https://www.ssh.com/pki/)
https://www.youtube.com/watch?v=3yuad7_bszE

Why This Matters:

1. Name the three main components which make up PKI.

* Public Key

* Private Key
 
* Certificates  

2. How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

* PKI, like a digital padlock system, protects data between your browser and a web server. When you visit a secure website (with "https://"), PKI uses certificates as virtual IDs to verify the website's authenticity. It then encrypts your data into a secret code before sending it. Only the web server, with its private key, can unlock and read the data, ensuring that your information remains safe and private during its journey over the internet.

3. What is the main weakness of the PKI architecture?

* Certificate Authorities can be pressured to sign certificates for entities that are unsavory, therefore allowing malicious actors to be 'trusted' by unwitting users.

## Things I want to know more about

What common certificates are known to be untrustworthy? How do we overcome this security threat?

# Read: Class 11

[Reading 1](https://www.forbes.com/sites/forbestechcouncil/2019/08/20/is-cybersecurity-automation-the-future/?sh=359e3941589c)
[Reading 2](https://cybersecurity.att.com/blogs/security-essentials/automated-incident-response-in-action-7-killer-use-cases)

Why This Matters: SIEM is major part of being a SOC analyst

1. How would a security team benefit from implementing a SOAR solution?

* Automation allows a cybersecurity team to focus on designing and implementing cybersecurity strategies instead of doing repetitive, tedious tasks on a routine basis.

2. Explain how a SOAR solution fits into the Incident Response process.

*  "With automation capabilities, you can move immediately from detection to response by blocking the domain automatically when your intrusion detection system detects the threat."

## Things I want to know more about

What commercial automation software is the most reliable for implementing cybersecurity strategies?

# Read: Class 12

[Reading 1](https://www.splunk.com/en_us/data-insider/what-is-a-security-operations-center.html)

Why This Matters: The SOC is the backbone of a large organization's security operations.

1. What are three tasks which SOCs often perform?

* Provide proactive, around-the-clock surveillance of networks, hardware and software for threat and breach detection, and incident response 

2. Explain what a SIEM solution is and how the SOC utilizes it in non-technical terms.

* A SIEM, like Splunk collects and organizes all the data coming from various sources within your network and offers your SOC team insights on threats and how to respond appropriately.


3. How does the typical SOC team structure resemble the structure of an IT Help Desk.

* It is a hierarchical system where junior analysts are the first to investigate alerts and determine the urgency. They escalate alerts as necessary when more expertise is required.

## Things I want to know more about:

What qualifications are standard for the different levels of SOC analysts?

# Read: Class 13

[Reading 1](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)

Why This Matters:

1. What are the benefits of a forward proxy?

* 

2. Explain the differences between a forward and a reverse proxy?

* 

3. Explain to your manager why your organization might benefit from implementing a reverse proxy?

* 

## Things I want to know more about

# Read: Class 14

[Reading 1](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

[Video 1](https://www.youtube.com/watch?v=hEgWPWIuq_s&ab_channel=ProfessorMesser)


Why This Matters:

1. List 2 differences between firewalls and an IDS?

* An IDS attempts to detect if there is malicious activity, where as a firewall indiscriminately blocks activity based on its rules.

2. Under what circumstances would you choose a network-based IDS over a host-based IDS?

* NIDS have quicker response time and are easy to implement, lowering the cost. This is preferable when protecting a large organization from external attacks. If you are worried about unauthorized users, a HIDS is better as it can monitor event/audit logs. 

3. Name 3 major drawbacks of a NIDS?

- Cannot track unauthorized users making changes to system files on a specific host. 
- Cannot see encrypted packets
- False Positive alerts are common

## Things I want to know more about

# Read: Class 16

[Reading 1](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

Why This Matters: Data breaches are a worst case scenario for any business that relies on their customer's trust

1. What were the three commands used for the attack?

* Get Credentials
* List Buckets
* Download Files

2. What misconfiguration of AWS components allowed the attacker to access sensitive data?

* unnecessary shell access still available 

3. What are two of the AWS Governance practices that could have prevented such attack?

* Reduce privileges (CLI) of all accounts that are not actively maintained by administrators
* Do not share roles across IAM profiles ( one for each EC2 instance, group, application, ect)

## Things I want to know more about

# Read: Class 17

[Reading 1](https://www.ibm.com/cloud/learn/vpc)

Why This Matters: VPC have great utility for businesses that want to shield internal resources from public facing resources.

1. What are some of the key features of the VPC model?

* Agility - scale resources dynamically
* Availability - redundant resources and fault-tolerant
* Security - logically isolated network, not mixed with other customers
* Affordability - save on hardware costs, labor, and unnecessary resources 

2. What are the three tiers that comprise the three-tier architecture model?

* Web/Presentation Tier
* Application Tier
* Database Tier

3. Describe the differences between a VPC and a VPN to someone you know from your previous job.

* A VPC is like a safe deposit box at the bank, that you can access from anywhere. It holds your valuable property and is not mixed with other boxes. A VPN is simply a secure connection between two things, where onlookers cannot see what is being transmitted.

## Things I want to know more about

How much do medium/large businesses pay for VPCs on average? Under what circumstances would a company choose to host their own data vs use a VPC?

# Read: Class 18

[Reading 1](https://www.citrusconsulting.com/introduction-to-aws-cloudwatch/)

1. Why This Matters: Cloudwatch provides realtime logs of AWS resources, making it a powerful tool for monitoring cloud-based systems.

Explain CloudWatch Events to a non-technical friend.

* Events are like highlights from sports, any notable activity would be reported 
providing the who/what/where/when/how. 

2. What do CloudWatch Logs helps us achieve?

* "CloudWatch Logs enables you to centralize the logs from all your systems, applications, and AWS services that you use, in a single, highly scalable service." You can use this information to identify patterns and create alerts for potentially malicous activity.

3. What capabilities does CloudWatch Anomaly detection have?

* Learns expected behavior
* creates alarms based on anomalies and suggests remediation


## Things I want to know more about

Is this considered a SIEM? or would you feed this info into something like SPLUNK?

# Read: Class 18

[Reading 1](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

[Video 1](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)

Why This Matters:

1. What are some of the IoCs that GuardDuty can detect?

* Detection of unauthorized login attempts or access to AWS resources.
* Compromised Instances, infected with malware, ect.
* Identification of EC2 instances that are exhibiting signs of compromise, such as communication with known malicious hosts or domains.

2. What are some of the data sources which GuardDuty can use?

* GuardDuty analyzes data from AWS services like CloudTrail events, VPC flow logs, DNS logs, and S3.

3. How does GuardDuty use access behavior to spot potential malicious activity?

* It establishes a baseline of normal behavior for your specific AWS resources. It then compares activity against that baseline and creates alerts for deviations. This could be increases in network traffic, bruteforce login attempts, or problematic API calls.  

Why This Matters:

## Things I want to know more about

# Read: Class 26

[Reading 1](https://www.toolbox.com/security/vulnerability-management/articles/cyber-threat-analyst-key-jobs-and-salary/)
[Reading 2](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/tracking-detecting-and-thwarting-powershell-based-malware-and-attacks)


Why This Matters: Threat Analyst is one of the most lucrative cybersecurity roles and play a key role in keeping sensitive information secure.

1. You just got a new job as a Cyber Threat Analyst, how would you explain your role to a family member?

* Cyber Treat Analysts maintain up-to-date knowledge on current and emergent threats to secure information systems, and help design strategies to mitigate those threats.

2.Explain what makes PowerShell such an effective attack vector.

3. What are two things you can do to mitigate attacks that leverage PowerShell?

## Things I want to know more about

# Read: Class 27

[Reading 1](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)
[Reading 2](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)

What is one of the major advantages of PowerShell Empire?
What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
What are the four main components needed to pull off an attack using PS Empire?
Bookmark and Rev

Why This Matters:

## Things I want to know more about

# Read: Class 28

[Reading 1](<INSERT HYPERLINK HERE>)
[Reading 2](<INSERT HYPERLINK HERE>)
[Video 1](<INSERT HYPERLINK HERE>)
[Video 2](<INSERT HYPERLINK HERE>)

Why This Matters:

## Things I want to know more about

# Read: Class 29

[Reading 1](https://owasp.org/www-community/Application_Threat_Modeling)
[Reading 2](<[INSERT HYPERLINK HERE](https://www.ockam.io/learn/blog/introduction_to_STRIDE_security_model)>)

Why This Matters: Threat Modeling is a proactive use of resources when an organization has a dedicated security team.

1. Explain threat modeling using real-world non-technical examples.

It is like securing your home:

- Identify valuable assets: Expensive furniture, electronics, personal documents.
- Threats: Burglary, fire, natural disasters.
- Vulnerabilities: Weak locks, flammable materials, lack of security measures.
- Mitigations: Install robust locks, use fire-resistant materials, implement alarms.

2. What are the four questions that can help us organize threat modeling?\

* What are we building?

* What can go wrong?

* What are we going to do about it?

* Is it effective?


3. You are the project lead for a new application. How would you explain the benefits of Threat Modeling to the rest of the team?

* Enhanced Security: By systematically identifying and addressing potential threats, we bolster the application's security posture.

* Early Risk Identification: Threat modeling helps us spot vulnerabilities in the design phase, preventing costly fixes later.

* Focused Mitigations: We can prioritize and implement security measures where they matter most, optimizing resource allocation.

## Things I want to know more about

# Read: Class 31

[Reading 1](https://archerint.com/what-are-yara-rules/)
[Reading 2](https://www.geeksforgeeks.org/threat-hunting-using-yara/)
[YARA Resource](https://github.com/Yara-Rules/rules)

Why This Matters:

1. What is the main goal of Threat Hunting and how is it different from traditional threat monitoring?

* The main goal of Threat Hunting is to proactively search for and identify potential security threats or anomalies within an organization's network or systems. It differs from traditional threat monitoring by actively seeking out threats, whereas monitoring primarily relies on predefined alerts and known patterns of malicious activity.

2. What are the four types of YARA rules and what does each one of them use to identify and classify malicious software?

* String Rules: Use specific strings or sequences of bytes to identify known patterns or characteristics in malicious software.
* Regular Expression Rules: Employ regular expressions to match complex patterns, allowing for more flexible and dynamic detection.
* Hexadecimal Rules: Search for specific byte sequences within files or memory dumps, which can be useful for finding unique indicators of compromise.
* Condition Rules: Combine multiple conditions and rules to create complex logic for identifying malware based on various criteria, including file attributes and content.

3. How are YARA rules similar to how Anti-Virus programs detect malicious software?

* YARA rules focus on pattern matching and behavioral characteristics, allowing for custom, fine-grained threat detection. Anti-Virus programs rely on signature-based detection, comparing file hashes or patterns against a database of known malware signatures. YARA offers greater flexibility in creating custom rules, while Anti-Virus programs are typically more user-friendly and provide real-time protection.


## Things I want to know more about: How often is the database of YARA signatures updated?

# Read: Class 32

[Reading 1](https://www.spiceworks.com/it-security/data-security/articles/what-is-malware-analysis-definition-types-stages-best-practices/)

Why This Matters: Malware analysis is a necessary to understand how malicious actors are attacking our system and how we can potentially harden our systems against future attacks. 

1. You just started a new job as a Malware Analyst. Explain your job responsibilities to a family member.|

* Investigate and analyze malicious software (malware), identify how malware operates and its potential impact.
Develop signatures and countermeasures to detect and mitigate malware, collaborate with incident response teams to contain and remediate infections. Stay updated on emerging threats and security trends, share findings and threat intelligence with the security community.

2. What are the six steps of the Malware Analysis process? What’s a good mnemonic you can use to remember it?

* Capture: Obtain the malware sample.
* Build Lab: Create a safe analysis environment.
* Install Tools: Set up analysis tools in the lab.
* Record Baseline: Document the starting environment.
* Investigate: Analyze the malware's behavior.
* Document Results: Summarize findings.

* Mnemonic: CBIRID (Capture, Build Lab, Install Tools, Record Baseline, Investigate, Document Results)

Mnemonic: "PRIDSC" (Pirates Really Insist on Diving Safely for Chests).

3. You are tasked with analyzing a new malware sample. Which type of malware analysis would you conduct first and why?

* Static - this type of analysis is quick and reveal a considerable amount of information without having to build out a controlled environment and risking more damage.

## Things I want to know more about

# Read: Class 33

[Reading 1](https://www.activecountermeasures.com/what-is-threat-hunting-and-why-is-it-so-important-video-blog/)
[Resource 1](https://www.activecountermeasures.com/)
[Resource 2](https://www.threathunting.net/sqrrl-archive)

1. How are Threat Hunting and Pentesting different?

* Threat hunting is a proactive, continuous process that aims to identify hidden threats and anomalies within an organization's network, while penetration testing (pentesting) is a controlled, periodic simulation of attacks to find vulnerabilities.

2. What is the primary objective of Threat Hunting?

* The primary objective of threat hunting is to proactively discover and mitigate security threats that might have evaded automated security tools, thereby reducing dwell time and enhancing incident response.

3. Your organization has a fully functioning SOC but not active Threat Hunting. How would you advocate for your security organization to start Threat Hunting activities?

* To promote the introduction of threat hunting in an organization with an existing SOC, educate leadership on its importance and provide evidence of recent industry cybersecurity incidents. Showcase the benefits of threat hunting, emphasizing cost-effectiveness, reduced dwell time, and improved incident response. Propose starting with a small-scale pilot program, ensuring the SOC team is well-trained and has the necessary resources, and highlight the need for continuous improvement in cybersecurity practices.

## Things I want to know more about

# Read: Class 34

[Reading 1](https://www.wgu.edu/blog/computer-forensics2004.html)

Why this Matters: Forensics is a highly specialized field within cybersecurity that has applications in legal and defense sectors.

1. What are the main differences between computer forensics and cybersecurity?

* Computer forensics involves post-incident investigation and the analysis of digital evidence to uncover details about cybercrimes or security incidents, emphasizing legal evidence collection and presentation. In contrast, cybersecurity is a proactive discipline focused on real-time prevention, detection, and mitigation of security threats and vulnerabilities, with an emphasis on safeguarding digital assets through various strategies and technologies. While both are integral to modern cybersecurity efforts, computer forensics is reactive, legal-oriented, and retrospective, whereas cybersecurity is proactive, technology-focused, and preventative in nature.

2. What are the six stages of a computer forensics examination?

* Readiness: Ensure training, legal understanding, and equipment preparation for investigators, addressing technical and non-technical issues.
* Evaluation: Assign roles, gather case details, and assess investigation risks.
* Collection: Collect evidence, use tools, conduct interviews, and seal devices for lab analysis.
* Analysis: Examine evidence, identify key information, maintain accuracy and documentation, and meet deadlines.
* Presentation: Summarize findings, offer security recommendations, and prepare court-ready evidence presentations.
* Review: Evaluate the investigation, identify areas for improvement, and enhance future processes.

## Things I want to know more about

# Read: Class 36

[Reading 1](https://portswigger.net/web-security/cross-site-scripting)
[Resource 1](https://www.rapid7.com/globalassets/_pdfs/whitepaperguide/rapid7-tcell-application-security-report.pdf)

Why This Matters:

1. Explain how a cross-site scripting attack works in non-technical terms.

* XSS is like a digital Trojan horse. Attackers inject malicious code into a website or web app, which is then unknowingly executed by other users' browsers. This code can steal sensitive data, manipulate content, or redirect users to malicious sites.

2. What are the three types of XSS attacks?

* Stored XSS: Malicious code is permanently stored on a website and delivered to users who visit the compromised page.
* Reflected XSS: The injected code is reflected off a web server and immediately executed when a victim clicks a crafted link.
* DOM-based XSS: The attack manipulates the Document Object Model (DOM) of a web page, often altering its behavior without server involvement.

3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?

* An attacker exploiting XSS can:

* Steal user credentials and sensitive data.
* Deface websites, change content, or redirect users to malicious sites.
* Execute actions on behalf of the victim, like sending malicious requests.

4. What are some security controls that can be implemented to prevent XSS attacks?

* Input Validation: Validate and sanitize user inputs to block malicious code.
* Output Encoding: Encode data before rendering it to prevent script execution.
* Content Security Policy (CSP): Define which resources are trusted sources for content.
* Web Application Firewall (WAF): Implement a WAF to filter and block malicious traffic.
* Regular Patching: Keep software, libraries, and frameworks up to date to fix known vulnerabilities.

## Things I want to know more about

# Read: Class 37

[Reading 1](https://www.zaproxy.org/getting-started/)

Why This Matters:

1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

* Penetration testing involves three primary stages: Reconnaissance, Exploitation, and Post-Exploitation. In the Reconnaissance phase, testers gather information and identify potential vulnerabilities. The Exploitation phase involves actively exploiting these vulnerabilities, while the Post-Exploitation phase focuses on analyzing results and providing clients with comprehensive reports.

2. Explain a “main-in-the-middle proxy” in non-technical terms.

* A "man-in-the-middle proxy" is like an online eavesdropper that secretly intercepts and listens to communications between you and a website, potentially compromising your privacy. Just as someone might overhear your coffee shop conversation, this tool can intercept and manipulate digital messages between your device and a website, potentially causing security issues.

3. What are the 2 spiders available for use in ZAP?

*  ZAP (Zed Attack Proxy) offers two key spiders for automated web application scanning: the Traditional Spider and the Ajax Spider.

4. What situations are they best suited for?

* The Traditional Spider is suitable for straightforward website structures, while the Ajax Spider is designed for modern web apps with complex, JavaScript-driven interactivity. These spiders help security professionals efficiently explore web applications, uncover vulnerabilities, and assess security.

## Things I want to know more about

# Read: Class XX

[Reading 1](https://www.technipages.com/what-is-burp-suite)

Why This Matters: Burp Suite Analyzes web app traffic.

1. Explain how Burp Suite allows us to analyze web application traffic.

* Burp Suite is a versatile cybersecurity tool used for web application assessment. It acts as a proxy server, intercepting and providing control over HTTP requests and responses. Security professionals use it to inspect and manipulate web traffic, assess vulnerabilities, and analyze server responses.

Repeater Tool:

2. What does the Repeater tool allow us to do with requests?

* Burp Suite's Repeater tool enables users to manually send and modify individual HTTP requests and examine corresponding responses. It offers a highly customizable and interactive approach to testing and analyzing web application behavior.

3. Why might this be a useful tool for an attacker?

* While intended for legitimate security testing, the Repeater tool can be misused by attackers. It allows precise request manipulation, response analysis, and customization of attacks, potentially aiding in bypassing security controls and conducting stealthy exploitation of vulnerabilities.

## Things I want to know more about: How frequently is this TTP used in attacks? How time intensive is it?

# Read: Class 39

[Reading 1](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/)

Why This Matters: SQL injection are still one of the largest vulnerabilities for public facing web applications

1. What is SQL injection?

* SQL injection is a type of cyberattack where malicious SQL (Structured Query Language) code is inserted into input fields or parameters of a web application, causing it to execute unintended database commands. This can result in data theft, data manipulation, or unauthorized access to the application's database.

2. Can you give an example of how a hacker could use SQL injection to gain unauthorized access?

* In a login form, a hacker could enter a specially crafted SQL statement as the username or password, such as < OR '1'='1 >. If the application is vulnerable, this input could manipulate the query to always return a valid login, allowing the attacker to access the system without a legitimate username or password.

3. What are some ways to prevent SQL injection attacks on a web server?

* To prevent SQL injection attacks, developers should use parameterized queries or prepared statements in their code, validate and sanitize user input, and implement input validation at both client and server sides. Employing web application firewalls (WAFs) and security libraries can also help filter out malicious input and protect against SQL injection vulnerabilities.

## Things I want to know more about

# Read: Class 41

[Reading 1](https://www.imperva.com/learn/application-security/penetration-testing/)
[Video 1](https://www.youtube.com/watch?v=pL9q2lOZ1Fw&ab_channel=TechInsider)

Why This Matters: Pentesting is crucial to understanding what level of risk your organization has.

1. How are the stages of a pen test very similar to those of the Cyber Kill Chain?

* The stages of a Penetration Test (pen test) and the Cyber Kill Chain share similarities as both involve identifying and addressing security vulnerabilities. In pen testing, the process includes reconnaissance, scanning, exploitation, and reporting. The Cyber Kill Chain outlines an attacker's steps, including reconnaissance, weaponization, delivery, exploitation, installation, command and control, and actions on objectives. While the goals differ (defense in pen testing, offense in the Kill Chain), they involve similar steps of finding and exploiting vulnerabilities.

2. Your manager has asked you to explain the benefits of a pentest to the company’s leadership. How would you lead this conversation?

* Penetration tests offer several key benefits to the organization. They help identify and prioritize security risks, allowing for the efficient allocation of resources to address critical vulnerabilities. Compliance requirements are met, enhancing the company's reputation and reducing the risk of fines. Regular pen tests improve the overall security posture, instill confidence in stakeholders, and can save costs by preventing costly data breaches. Additionally, they provide a competitive advantage by showcasing the company's commitment to cybersecurity.

## Things I want to know more about

# Read: Class 42

[Reading 1](https://www.varonis.com/blog/what-is-mimikatz/)

Why This Matters: Mimikatz is a well-known pentesting tool

1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

* Pass-the-Hash (PtH): It retrieves and uses hashed passwords (NTLM or Kerberos) stored in memory to authenticate as a user without needing to know the plaintext password. When a user logs into a Windows system, their password is hashed and stored in memory. Mimikatz can extract these hashed credentials and use them to authenticate as that user on other systems without needing the actual password. This is possible because Windows historically used these hashes for authentication, and an attacker can use them as a "pass-the-hash" to access resources.
* Pass-the-Ticket (PtT): This technique extracts and reuses Kerberos tickets, allowing an attacker to impersonate users and access resources. Kerberos tickets are used for authentication in Windows environments. Mimikatz can extract these tickets from memory and reuse them to access resources as if they were the legitimate user. This "pass-the-ticket" attack allows attackers to impersonate users without knowing their passwords.
* Overpass-the-Hash (Pass-the-Key): It involves extracting the Kerberos Ticket Granting Ticket (TGT) and reusing it to request service tickets, enabling unauthorized access to services.
* Pass-the-Cache (PtC): Mimikatz can access cached credentials, which might include plaintext passwords or hashes stored on a system.
* Pass-the-Package: This technique exploits the LSASS process to extract credentials from memory, including plaintext passwords or hashes.
* Golden Ticket: It allows the creation of a forged Kerberos ticket, granting unauthorized access to any service or resource within a domain.

2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

* Credential Guard: Credential Guard is a Windows security feature that protects credentials by isolating them in a secure container. It prevents Mimikatz from extracting credentials from memory as they are securely stored, making pass-the-hash and pass-the-ticket attacks ineffective.

* Use of Multi-Factor Authentication (MFA): MFA adds an extra layer of security by requiring users to provide multiple forms of verification, such as a password and a one-time code from a smartphone app. Even if an attacker extracts credentials with Mimikatz, they would still need the additional verification, reducing the effectiveness of credential theft.

* Regular Patching: Keeping systems and software up-to-date with security patches helps prevent Mimikatz attacks as many vulnerabilities that allow credential extraction are patched in updates.

* Monitoring and Intrusion Detection: Implementing robust monitoring and intrusion detection systems can help detect and respond to suspicious activity, including the use of Mimikatz. It allows for early detection and mitigation of potential threats.

## Things I want to know more about

# Read: Class 43

[Reading 1](https://www.geeksforgeeks.org/what-is-sniffing-attack-in-system-hacking/)

Why This Matters:

1. Explain a Sniffing attack using non-technical terms.

* A sniffing attack like someone eavesdropping on a private conversation. In the digital world, it's when a malicious person secretly listens to the communication between your computer and a website, like a spy overhearing your chat. They can then steal sensitive information, like passwords or credit card details, which can be used for nefarious purposes.

2. What are the two types of sniffing attacks and what are some pros and cons of each approach?

* Passive Sniffing: Pros - It's harder to detect as the attacker quietly listens; Cons - It doesn't work if data is encrypted.
* Active Sniffing: Pros - It can decrypt encrypted data, allowing access to sensitive information; Cons - It's easier to detect because it actively interferes with data.

3. How does encryption protect traffic against sniffing attacks?

* When data is encrypted, it's scrambled into a code that only the intended recipient can decipher. So even if someone is listening (sniffing), all they get is gibberish. This makes it incredibly difficult for attackers to make any sense of the stolen information, rendering their efforts useless. Using current encryption standards is key!

## Things I want to know more about

# Read: Class 44

[Reading 1](https://www.csoonline.com/article/567067/what-is-metasploit-and-how-to-use-this-popular-hacking-tool.html)

Why This Matters: Metasploit is a popular tool for pentesting and can be leveraged throughout all phases.

1. Explain what Metasploit is using non-technical terms.

* Metasploit is like a digital toolkit that ethical hackers and security professionals use to test computer systems for vulnerabilities. Imagine it as a set of special tools, like a Swiss Army knife for cybersecurity. These tools help experts find weaknesses in computer systems, just like a locksmith might test locks to make sure they're secure. Once they identify these weak points, they can help fix them, making the digital world safer for everyone. Metasploit is all about finding problems before the bad guys do, so it's an essential tool in the fight against cyber threats.


## Things I want to know more about

* How often is Metasploit updated in response to newly discovered vulnerabilities? 