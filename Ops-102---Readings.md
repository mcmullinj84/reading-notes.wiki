# Read: Class 01
https://www.bloomberg.com/news/features/2018-10-04/the-big-hack-how-china-used-a-tiny-chip-to-infiltrate-america-s-top-companies

1. How is a hardware hack different than a software hack?
  * The hardware hack uses physical tools/components to exploit a system
2. What are the two ways for spies to alter a computer’s hardware?
  * Interdiction - manipulating something while in transit
  * seeding - changing a system from the beginning, as seen in this latest Chinese plot. 
3. Explain how the hack worked.
  * The Chinese military developed microchips designed to carry out attacks but disguised as signal conditioning couplers. They inserted the microchips into server motherboards that were eventually sent to unwitting customers. The microchip allowed the servers to be modified by the Chinese and communicate with their computers.

4. How were investigators able to trace the chips back to the source?
  * U.S. investigators were able to follow the supply chain and used communications intercepts, informants, and tracked phones in order to track the hardware back to the PLA.

## Things I want to know more about - 
What hardware is most likely to be hacked and why? Are there other countries that have produced similar hardware hacks?

# Read: Class 02

1. Which is better in a CPU, more cores or higher speed? Under which circumstances is that true? How many CPU cores does a computer need?
  * Both cores and speed are important, cores allow multiple threads to be processed at the same time, while the speed will determine how fast it processes data. Basic computers will need at least 6 cores.
2. What details are you looking for when finding a motherboard which fits your processor?
  * You need to ensure the socket is compatible with your CPU. You want to have onboard Wifi, bluetooth, multiple RAM slots, and support for a graphics card
3. What are the tradeoffs you’d evaluate while selecting a storage device?
  * The main tradeoffs are speed and reliability which come at the cost of higher prices.
  * M.2 = fastest, expensive
  * SSD = pretty fast, medium cost
  * HDD = slower, low cost
4. Think about others with a background similar to yours. How would you explain to them the key parts of a computer, in a way they’d best connect with?
  * The CPU is the commander of the computer, responsible for the most important functions
  * The motherboard is the office space that allows all the different parts of a computer a purpose built space to work in
  * RAM is like a whiteboard, it is great for the temporary storage of data
  * Storage drives are like large filing cabinets where permanent data is stored
  * Graphics card is a supercharger that add additional capability to your computer
## Things I want to know more about
  * What component producers are the most reliable from a cyber security prospective? Which one’s have a bad track record?

# Read: Class 03
https://web.archive.org/web/20220312030901/https://www.lifewire.com/beginners-guide-to-ubuntu-2205722
https://www.youtube.com/watch?v=5ocq6_3-nEw

1. What is the BIOS?
  * The Basic Input Output System is a system utility software that runs during the booting process. It is critical to turning on the rest of the hardware. 
2. Use analogies from your previous background to explain what happens during the booting process?
  * The BIOS is like a middle manager, it receives the order to start working from the CPU, does some initial work and then delegates the remaining functions to its subordinates. 
3. What is the “Power On Self Test”?
  * It is an initial self test that “checks the hardware for compatibility, connection and ensures there are no errors before loading the operating system” (https://www.learncomputerscienceonline.com/bios/)
4. What is the CMOS?
  * Complementary Metal Oxide Semiconductor (CMOS), is a chip that stores critical data (user settings) used by the OS during the booting process. It works with the BIOS during computer booting process.
5. What is the CMOS battery?
  * The CMOS battery powers the CMOS when the system is turned off. It allows the CMOS to store data while the rest of the computer is off. Average life span of a CMOS battery is 5 years.
## Things I want to know more about:

Is it impossible to change to ROM (read only memory) on a BIOS for example?

# Read: Class 04

https://web.archive.org/web/20220312030901/https://www.lifewire.com/beginners-guide-to-ubuntu-2205722
https://www.youtube.com/watch?v=5ocq6_3-nEw

1. What is Ubuntu?
  * Ubuntu is a desktop Linux OS, it is created through open-source collaboration, remains free to install and modify.
2. Why would you choose to install the LTS version over regular Ubuntu releases?
  * A Long-Term Support (LTS) version is supported for at least 5 years, thus it is better for people who don't like to upgrade an OS regularly. The regular Ubuntu release provides the most up-to-date software and recent Linux kernel, allowing users to run the most up to date applications/programs.
3. What is the Ubuntu GNOME Shell?
  * GNOME is the graphical display that allows you to visually see and organize open windows, multiple desktops, and applications.
4. How do I install software from the command line?
  * Open a terminal window and input the following:
`sudo apt update && sudo apt upgrade -y`
## Things I want to know more about

Have any open-source Operating Systems like Ubuntu been exploited from the inside by threat actors?

# Read: Class 05
https://ubuntu.com/tutorials/command-line-for-beginners#1-overview

1. Explain the terms “shell”, “terminal”, “cli”, and “command prompt”. Why are these still used today, when we have graphical interfaces?
  * Terminal - was a basic end-user display and keyboard designed to interact with a mainframe computer. The system would accept text inputs from the terminal and return text outputs. 
  * Shell - is a master program that coordinates the commands input by users.
  * Command Prompt - opening a terminal to get to a shell
  * Command Line - a shell running in a terminal
2. What are the commands to change directories, list the file’s contents and rename/move files? Each of these tasks required its own program or command: one to change directories (cd), another to list their contents (ls), a third to rename or move files (mv), and so on.
  * <cd> = change directory
  * <ls> = list contents
  * <mv> = move files
3. What are relative and absolute paths? What is special about starting with a ~ (tilde) or a ‘/’ character in the path?
  * Relative paths depends on what directly you are currently in, whereas absolute paths will have the same effect no matter where you are working currently.
  * <~ > will start from the home directory
  * </> is an absolute path that switches to the root directory
4. Explain what Linux is, using anything except English. 
  * ![image](https://user-images.githubusercontent.com/130166608/231581323-1a712d5c-0403-46da-b757-69b82a48589f.png)
  * [Photo Credit](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.linuxtrainingacademy.com%2Flinux-directory-structure-and-file-system-hierarchy%2F&psig=AOvVaw2EfkidssfJsp9HLVuO36cM&ust=1681418888482000&source=images&cd=vfe&ved=0CAQQjB1qFwoTCLjsic-bpf4CFQAAAAAdAAAAABAI)

## Things I want to know more about:
Is this this a marketable coding language or more useful for personal use?

# Read: Class 06

https://arstechnica.com/information-technology/2016/07/the-wrt54gl-a-54mbps-router-from-2005-still-makes-millions-for-linksys/

1. What makes the Linksys WRT54GL famous?
  * It's reliability, support of open source firmware and market staying power
2. Given it’s age, why do people continue to buy the Linksys WRT54GL?
  * It is reliable andyou are able to use open source firmware.
3. What does the “WRT54GL” stand for in the name?
  *  WRT = Wireless RouTer, 54 = 54 Mbps, 8 = 802.11g, L = Linux
4. What did Linksys sell before routers?
  * "Home Networking Kit" which was essentially a wired router for homes
5. When did Linksys preview their first consumer router?
  * 1999
6. Who suggested to name it a “router”?
  * Bill Gates
7. What happened when Cisco replaced the Linux-based firmware with the VxWorks platform?
  * They made it difficult to use open source firmware. This resulted in customer protest and a court case that eventually released the software license.
8. Why doesn’t the WRT54GL model need to be modified to abide by the new FCC rules?
  * It does not operate on the 5GHz band.
9. Does the WRT54GL model still get updates from Linksys?
  * As of 2016, yes.

## Things I want to know more about:

What other hardware has lasted 10+ years and not had any major security vulnerabilities?

# Read: Class 07

https://www.ssh.com/academy/ssh/protocol 

1. What is the Secure Shell (SSH) Protocol?
  * It is a secure remote login method from one computer to another. Features strong security.
2. What are the typical uses of the SSH protocol?
  * secure access for users, automation, interactive/automated file transers, issuing remote commands, managing network infrastructure and critical mission components.
3. How does the SSH protocol work?
  * > The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.
4. How is the data kept safe when transmitted between the SSH client and server?
  * Encryption (AES), hash algorithms,
5. What is SFTP?
  * SSH File Transfer Protocol (SFTP) is a widely used secure file transfer over SSH.

https://www.comparitech.com/net-admin/what-is-rdp/

1. What is Windows Remote Desktop Connection?
  * Is a tool used to connect to a remote Windows PC or server over the internet or on a local network. 
2. What is RDP?
  *  Remote Desktop Protocol allows remote users to see and use windows on a device in another location. It requires a RDP server and a RDP client.
3. What is the RDP port number?
  * TCP/UDP port 3389

## Things I want to know more about
What is the limit of devices that can be controlled by a single PC?

# Read: Class 08

https://www.lifewire.com/iso-file-2625923

1. What is an ISO File?
  *  ISO, aka image, is a single file that represents a collection of other files, programs, that will work together.
2. How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?
  * Windows has a disc image burner.
3. How do you create an ISO file?
  * Create an ISO file from a disc or collection files, you will need a specialize program to do it.
4. How do you mount an ISO file?
  * Open the file in a disc emulator. This allows the computer to view the virtual drive as a physical one.

## Things I want to know more about

Can computers effectively scan ISO files for security threats? 

# Read: Class 09

https://www.lifewire.com/command-prompt-2625840 

1. What is the Command Prompt?
  * A CLI app on Windows devices.
2. How do I access the Command Prompt?
  * Run command <C:\Windows\system32\cmd.exe>
  * or find it under apps in the GUI
3. What are some of the most commonly used commands?
  * del = delete
  * dir = shows a list of all files/folders in a directory
  * https://www.lifewire.com/list-of-command-prompt-commands-4092302 - a comprehensive list of high frequency commands
4. What is Windows Power Shell?
  * Is a more advanced CLI available in newer versions. May replace Command Propt
5. What is Windows Terminal?
  * a new Microsoft approved way of using Command Prompt and Powershell. Used in Windows 11.


## Things I want to know more about

What CLI do most cybersecurity professionals use and why? Is it worth using Windows Terminal since it is newer?