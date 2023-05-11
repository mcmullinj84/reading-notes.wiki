# Read: Class 01

Why This Matters: System Restore is a helpful tool in Windows that can return your system to its previous working order.

Using System Restore is like doing a factory reset on any kind of electronic, but in a more targeted way.  Instead of getting rid of all updates/changes, it has the ability to revert back to a specific build/update where your system was functioning correctly. It is important to note that System Restore will not restore any deleted files.

Important - To execute System Restore through the terminal (Command Prompt) type `rstrui.exe` 

## Things I want to know more about

How many restore points will Windows maintain by default? Is it possible to have more and is this recommended?

# Read: Class 02
https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github 
https://code.visualstudio.com/docs

Why This Matters: 

Github is a code hosting platform that enables collaboration on projects. Key features on GitHub include creating a repository, utilizing branches, making changes to a file and pushing them to Github as commits, and opening and merging a pull request. 
VS Code is a source code editing software that accepts extensions for multiple languages. 
## Things I want to know more about
Is Github the industry standard for hosting code? are there any competitors and if so, what are their strengths and weaknesses.

# Read: Class 03

[Reading ](https://www.pearsonitcertification.com/articles/article.aspx?p=2260779&seqNum=5)

Why This Matters: An IT help desk is the front line of a companies IT staff that users interact with and an entry level position for many starting in Tech. Understanding the role and its competencies will help prepare us for a new career in the industry.

A Help Desk Professional require both technical skills and soft skills in order to effectively keep systems running and represent the IT staff in a professional manner. The Help Desk is the first interactions many customers interface with when they require product support. Help Desk employees need to be skilled at troubleshooting and critical thinking in order to effectively solve problems and deliver value.

## Things I want to know more about

How common is it for cybersecurity professionals to start in a help desk role?

# Read: Class 04

[Reading](https://www.professormesser.com/free-a-plus-training/220-902/how-to-troubleshoot/)

Why This Matters: Troubleshooting is a major part of working with technology as both a student or as a professional.

### Troubleshooting Process
  * Step 1: Identify the Problem - document all symptoms, ask the end-user questions, identify what changes have occurred and break up issues into individual problems.
  * Step 2: Identify what may have caused the problem - start with most obvious issues, the simplest explanation is often the most likely, make a list of possible problems
  * Step 3: Start testing theories - Start at top of the list of problems and work through it. If you still haven't solved the problem, call an expert
  * Step 4: Implement Solution - plan the timing of the implementation appropriately (don't interrupt work processes unnecessarily), insure you have a plan B + C incase things don't go as planned
  * Step 5: Test the fix - After you apply the fix, make sure the problem is actually solved
  * Step 6: Create preventative measures - ensure this problem doesn't occur in the future and create documentation 


## Things I want to know more about
What are the most reliable public databases for troubleshooting documentation? How do companies usually maintain an internal database with this information?

# Read: Class 05

[Reading](https://www.upguard.com/blog/smb-port)

Why This Matters: Server Message Block (SMB) Protocol is used on a daily basis to share access to data and external devices on a network. 

SMB is based on a client-server relationship. It allows users to access information on a remote server.

  * SMB uses port 445 or 139.
  * Microsoft has created multiple editions of SMB; 1.0, 2.0, 3.0, and is currently on 3.1.1 as of 2015 and the release of Windows 10. 3.0 features end-to-end encryption and a AES-based signing algorithm. 3.1.1 can prevent man-in-in-the-middle attacks and cluster dialect fencing
  * SMB requires an open port on a computer or server to communicate.
  * Printers commonly communicate via Port 139.
  * WannaCry ransomware exploited SMB protocol on older Windows computers that weren't updated. An update has since been released by Microsoft
  * The best way to secure ports 139 and 445 is to avoid publicly exposing the ports, keep systems updated, maintain backups, use a firewall and/or endpoint protection, use a VPN to encrypt your network traffic, establish a VLAN, and use MAC Address Filtering.


## Things I want to know more about
What is cluster dialect fencing?

How do I set up a VLAN and it what is its utility on a home network or small office setting?

# Read: Class 06

[Reading 1](https://www.thewindowsclub.com/windows-defender-security-center)

[Reading 2](https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/)
Why This Matters: Windows has an overwhelming majority of the market share in business computing. Understanding their integrated security features is important.

Windows Defender 
  * Device performance + health - monitors battery life and storage capacity, tracks updates for the OS and drivers. 
  * Firewall + network protection - Manages Windows firewall and network troubleshooting.
  * Family options - allow you to control parental settings for all family devices, such as limiting internet time or purchases
  * App + browser control - set Windows defender to warn/block unrecognized or malicious apps.
  * Settings - Allows you toggle on/off notifications.
 
Event Viewer
  * Provides a detailed log of all applications as well as error events.
  * Helpful in root cause analysis
  * Tabs include Applications Log, Security Log, and System Log.
  * Application events are categorized as either information, error, or warnings. Event IDs are useful for finding solutions to error.
  * Security events are categorized as either Audit Success or Audit Failure. Searching for Audit Failures will show you failed login attempts
  * System events are also categorized as either information, error, or warnings.
  * Windows Logs - will provide an overview of events occurring at each level. 

## Things I want to know more about
Does Windows Defender create compatibility issues with third party security software? What key areas of cybersecurity does Windows Defender not cover?

# Read: Class 07

[Reading 1](https://www.techthoughts.info/ps1-should-you-learn-powershell/)
[Reading 2](https://www.theregister.com/2019/02/26/malware_ibm_powershell/)
[Video 1](https://www.youtube.com/watch?v=fe5Mbszdu9M)

Why This Matters: PowerShell is a powerful tool for Microsoft systems often used by network/system administrators to automate tasks.

  * PowerShell was created for Microsoft and is an object based language as opposed to bash, which is a string based language. Major platforms such as Linux, VMware, AWS, Azure, and Oracle all support the use of PowerShell. 

  * PowerShell is used by malicious actors to inject code directly into the memory without effecting the filesystem and often evading traditionally security controls. It is possible to "wrap protections around PowerShell to stop it from being abused". 

  * PowerShell attacks have increased by 600% between 2018 and 2019. PowerShell attacks are considered "living off the land" because they use tools already working in your network.

  * PowerShell commands can be executed through macros on downloaded documents.

## Things I want to know more about

Is PowerShell protected by default or is it vulnerable in its original state? What key steps should a network admin do to prevent PowerShell from being abused on their network.

# Read: Class 08

[Reading 1](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)
[Reading 2](https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/)

Why This Matters: Windows Registry stores program configuration settings. Knowing its capabilities can help enable "hidden features" and tweak options

Windows Registry
  * Windows registry is system-wide registry of settings. You can also access user-specific settings
  * data is stored in groups known as keys and values.
  * editing/deleting files in the registry may result in serious damage to your computer
  * Registry hacks include: Stop Other User Accounts From Shutting Down Your PC, Block User Accounts From Running Specific Apps, Disable SMBv1 on Windows 7 for Security:

Event Viewer
  * Window Event Viewer provides detailed analysis of all running apps in Win 10.
  * It is helpful for root cause analysis.
  * Application Log records events related to the interface, Security Log shows events related to login attempts and other security features, System Log tracks events related to pre-installed Win 10 programs.

## Things I want to know more about
Can I easily interact with these programs using Powershell or Command Prompt. Are there any advantages/disadvantages to doing so?

# Read: Class 09

[Reading 1](https://www.thinkhdi.com/library/supportworld/2017/you-want-to-write-an-sop.aspx)

Why This Matters: Standard Operating Procedures (SOPs) provide the foundation for efficient and consistent organizational output.

 * SOPs need to updated and regularly maintained, especially in the tech sector.
 * Guiding Principals: Simplicity, Portable, Flowcharts/Diagrams = good, Consistency, Remember your Audience.

## Things I want to know more about
Who is usually responsible for maintaining SOPs in a tech organization? How frequently are they reviewed and updated generally?

# Read: Class 10

[Reading 1](https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html)
[Reading 2](https://www.veeam.com/documentation-guides-datasheets.html?productId=42&version=product%3A42%2F162)


Why This Matters: Veeam is a VM backup software. Backing up systems is foundational for having a secure system and maintaining precious data.

  * VeeamZip compresses backups into zip format that uses about half as much storage as the disk requires in its these normal state.
  * Veeam can be used for multiple types of VM files (.vmdk, .vmx and others for VMware; .vhd, .vhdx, .xml and others for Hyper-V)
  * Veeam is compatible with Microsoft software like Sharepoint and MS Exchange
  * VeeamZIP detects and ignores empty blocks within virtual disks when being backed up.

## Things I want to know more about

Does Veeam agent work for Ubuntu systems as well?

# Read: Class 11

[Reading 1](https://www.n-able.com/blog/ssd-data-recovery-best-practices)
[Reading 2](https://www.lifewire.com/how-to-erase-a-hard-drive-using-dban-2619148)

Why This Matters: SSD are the most common storage devices in modern personal computers.

  * 'Bad blocks' are created by memory corruption or physical damage
  * File system repair - can sometimes correct the SSD if there is no physical damage or connection issues
  * Recovery options include: Formatting the drive and redownloading the OS, Power cycling the SSD, Idling the boot menu, Updating the SSD firmware, and updating drivers (windows)
  * Data recovery is possible in most circumstances but after an SSD fails, it should not be relied upon again.
  * It is recommended to monitor SSD health by tracking operating temperature and performance metrics, buy SSDs equipped with SMART, and regularly backup your data.

Darik's Boot and Nuke (DBAN)
  * DBAN is a free data destruction program
  * DBAN cannot run while the OS is functioning (needs to come from external device, i.e. CD/USB)
  * DBAN supports multiple data sanitization methods, including DoD approved methods. "dodshort" is recommended by DBAN
  
## Things I want to know more about
How easy is it to recover data if it has only been overwritten once?

# Read: Class 12

[Reading 1](https://turbofuture.com/computers/Introduction-to-pfSense-An-Open-Source-Firewall-and-Router-Platform)

Why This Matters: pfSense can probably be used to simulate network activity and would be helpful in our lab environment

  * pfSense is an opensource firewall and router platform
  * It is designed to installed on PCs or embedded devices
  * pfSense is very flexible and can be used in a home or a large organization setting.
  * You only need a computer with atleast two network cards to run pfSense on a PC 
  * there is support options available for commercial users 
According to the article there are lots of applications:

> "Popular Uses for pfSense: LAN/WAN router, Internet cafes, Wireless hotspot (captive portal), VPN router, Firewall, DHCP/DNS server, Wireless access point, Transparent squid proxy server, Multi wan router or load balancer, DNS blacklist, Port forwarding/NAT (network address translation)" 

## Things I want to know more about
Does pfSense have any known vulnerabilities? How frequently are updates released and are they automatic?

# Read: Class 13

[Reading 1](https://www.joe0.com/2017/06/11/importance-of-virtualization-in-the-amazon-ec2-cloud/)

[Reading 2](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://www.dummies.com/wp-content/uploads/Privileged-Access-Cloud-Security-For-Dummies-Thycotic-Special-Edition.pdf)
[Video 1](https://explore.skillbuilder.aws/learn/course/external/view/elearning/1990/aws-cloud-practitioner-essentials-core-services)

Why This Matters: AWS has one of the biggest cloud services in the world and is used by lots of businesses.

  * Clouds have high availability, low upfront capital expense, reduce maintenance for an IT team, and have integrated security tools.
  * Amazon EC2 relies on virtualization to function, which the user can control through a web interface
  * Cloud infrastructure introduces new security risks, a lot can be mitigated by properly controlling which users have access to certain information.


## Things I want to know more about
What cloud computing service is more popular with businesses and does it vary significantly by industry?

# Read: Class 14: Psychological Safety

[Reading 1](https://web.archive.org/web/20221125192300/https://www.nytimes.com/2016/02/28/magazine/what-google-learned-from-its-quest-to-build-the-perfect-team.html)

Why This Matters: Being a part of a team is integral to today's work culture. Making it a success relies on creating a psychologically safe area for your team to express their ideas.

  * Empathy
  * Providing the why
  * Turn-taking 

  * I have been on a few good and bad teams. My the most effective team I was on handled the a workload of an organization 3 times our size. We all came from vastly different backgrounds but fundamentally empathized with each other and allowed everyone to play to their strengths. Our leader was able to empathize with us, clearly explained the 'why' of our mission, and added levity when needed. Most importantly, if any team members had had a legitimate problem, our leader was quick to drop what he was doing to make an action plan.

  * Teams that have a high degree of psychological safety will be more successful.


## Things I want to know more about: 
What are the best early steps you can take to create psychological safety.

# Read: Class 14

[Reading 1](https://www.pcworld.com/article/478239/how-to-remove-malware-from-your-windows-pc.html)

Why This Matters: Malware is extremely dangerous to a computer system for a company and can often spread.

  * Safe Mode - will disconnect your PC from the internet and only use the required programs. 
  * Delete Temporary Files - you can use disk clean up on Windows. Do this before scanning for viruses
  * Malware Scanner - if your pre-existing protection did not stop the infection, try a different program , ideally an on-demand scanner (BitDefender, Malwarebytes, Kaspersky Virus Removal are good options)
  * Check browser settings - Malware often changes the settings
  * Be proactive about future malware attacks by keeping antivirus software up to date and backing up your system


## Things I want to know more about: 
Is windows defender enough as a real-time antivirus scanner?


