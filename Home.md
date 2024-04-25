Welcome to the SYS-140-Journal wiki!

Textbook:
https://www.oreilly.com/library/view/complete-comptia-a/9780134393193/title.html


Lab Journal - Accessing Virtual Machines:

To begin this lab, I downloaded a software called VMware Workstation Pro. This allows for the simulation of computers on our computer which will allow us to potentially harm this fake computer instead of our real computer. We downloaded two versions - one being for Windows 10, and the other being for Linux.
Two words regarding virtual machines:
Virtual: not physically existing as such but made by software to appear to do so
Software: the programs and other operating information used by a computer
Two commands:
I imported a virtual machine onto the computers in the lab
I downloaded Ubuntu Linux and created a virtual using this Operating System


Lab Journal - Data Types and Representation:

Converting binary to decimal is relatively simple, you add the powers of two, which are indicated by 1s and 0s. If there is a 1, you add that power of 2, if there is a zero, you don’t.
Converting hexadecimal to decimal is slightly more complicated, as there are both numbers and letters, however the main idea is similar. You multiply each number by the power of 16 in the position it holds, and then add each number to get your desired answer.
I did not notice any patterns with the “float toy” section, though I may just not have been perceptive enough.


Reading Journal - Intro to Number Systems

A number system can be used to create any number using the base of another number as its benchmark measurement. Base 10 is what we’re most familiar with as we’re taught it from birth. The concept of “zero” in bases is incredibly important since it acts as a placeholder for other numbers.

Binary is important because it simplifies the process to only two states; 1 or 0. This is especially important because computers run off of binary interpretations and electrical pulses. Octal and Hexadecimal are also important, more so with the latter than the former.

In Binary, numbers can be represented as negative using the Two’s Complement method, wherein the digit furthest to the left represents its value in a negative sense when it is represented as 1.

Hexadecimal notation can encompass a much broader range of numbers with less digits overall. It can be translated to and from binary with ease.


Reading Journal - Processors:
1. What are the types of cache in the processor and what do they do?
There are three types of cache in and around the processor. First is the quickest of the three, the L1, L2, and L3 cache, which are all located in or near the main CPU housing. The second cache is RAM, which is located on the motherboard, and is slower than the previous. The final is a hard drive, which is located furthest from the CPU, indicating that it is the slowest option of the three.
2. What is the difference between a CPU and a GPU? How do they process information differently?
The CPU works with hard data and contains a relatively small amount of cores, while the GPU works on video and graphical data and houses hundreds of smaller cores.
3.What are three different things used to cool processors?
Three different types of cooling for processors include heat sinks, air cooling via fans, and thermal pastes/pads.



Lab Journal - The CPU: 
1. What must you do with data in order for a CPU to perform functions on it?
Data must be represented in a language that can be understood by the CPU, i.e. data must be in binary.
2. Where does data go while the CPU is working on it?
Data is stored in registers while the CPU determines what must be done.
3. What are flags and what are they used for?
Flags are used to denote the current state or value of data.


Lab Journal - CPU & Motherboard:
1. https://ark.intel.com/ gives you CPU Specifications, Supplemental Information, Memory Specifications, GPU Specifications, Expansion Options, Package Specifications, Advanced Technologies, and Security & Reliability for every CPU. Which sections has information on:
Encryption technologies built in to CPU.
                Security and Reliability
 The types of graphics output the CPU is capable of.
		GPU Specifications
 Integrated Audio
		I could not find anything related to audio
 The maximum number of CPUs supported.
		Package Specifications
2. How might it be helpful to use a tool like the CPU stress test we used in part 2 of this lab?
These tools can help you preemptively know your CPU’s limits before actively stressing your computer and causing permanent damage.
3. What are the names of the processors you referenced in this lab. Some were manufactured by Intel, one was of your choosing.
The Intel Xeon and Intel Celeron CPUs were referenced in the lab, and I referenced the AMD Zen 2 CPU used in the PS5.


Reading Journal - Memory: 

When planning a memory installation or upgrade, what must you determine first?
	
Prior to a memory installation or upgrade, one must determine the amount of memory you have to begin with, the maximum amount of slots available and how many are currently in use, and the maximum amount of RAM supported by the motherboard.

What is Windows Disk Caching?

Windows Disk Caching is the action of allocating memory on the disk drive to be used as RAM. 

Give an example of Flash Memory and why it is used instead of RAM memory.

An example of Flash Memory is downloading songs onto an iPod Shuffle 1st generation. This device could be plugged into a computer via USB and could download songs and other .mp3 files. The files would remain on the iPod and could be repeated back to the user on demand.




Lab Journal - Process Monitor:

1. Define 3 terms or concepts used in this lab:

Process - a process is a program instance handled by the CPU

The “Waiting” Process - the waiting process is when something can be ran by the CPU but needs to wait for the CPU to execute it

Crash - a computer program such as a software application or an operating system stops functioning properly and exits

2. For each process in the main window, what does the Process Monitor display(column headers), other than the Process ID (PID) and explain what these are (you can look these up in an outside resource)?

The other headers include: CPU, Private Bytes, and Working Set.
The CPU shows how much of the CPU that the program is utilizing
Private bytes “indicates the total amount of memory that a process has allocated, not including memory shared with other processes” via Google
The Working Set “contains the most recent pages in RAM that have been allocated by a specific process” via Google


Lab Journal - Volatility: 
 
1. What does the program Volatility or vol.exe do?

This program allows you to directly access the contents of memory.

2. What are images on computer disks and RAM?

Images in disks and RAM are effectively snapshots of what was present in the RAM or disk at that current time.

3. When discussing computer commands, what is syntax?
	
Syntax is the language with which we communicate with the computer, i.e. what we type in as commands and what the computer understands.

4. When discussing computer commands, what is a path?

A path is “the specific location or route through which a file or directory can be accessed within a file system” via Google.

5. What does it mean to extract a file?
To extract a file is to remove the file into its smaller, intentional size and components.

6. What is a memory dump?
A memory dump is the placement of an image (of RAM or of a disk) into a folder or other file.

Lab Journal - RAID:
1. What are the two things that RAID achieves?

RAID can increase the speed of which that information can be stored and received, while also adding a layer of protection to your data.

2. Which RAID configurations are used to protect DATA?

RAID configurations 1, 5, and 10 are all used to protect data.

3. Which RAID configurations improve performance?

RAID configuration 0 improves read AND write speed at the same pace, configuration 1 improves only read speed, configuration 5 increases only read speed, and configuration 10 improves read AND write speed, but improves read speed by double the amount it improves the write speed.

4. What is "fault tolerance"?

Fault tolerance is the ability for drives to fail and for the data in these drives to remain intact.


Reading Journal - Computer Design and Troubleshooting:

1. What are POST codes?

A POST - Power On Self Test, is a means of running diagnostics, and the POST codes are two-digit hexadecimal coding that is output to a specific device called a POST test card.

2. What is the BIOS?

The BIOS - Basic Input/Output System, is the portion of the computer that enables the entire computer to power on. On top of this, it also is in charge of the flow of information to and from the computer operating system and hardware.

3. What is the difference between a thin client and a desktop workstation(thick client)?

Thin clients are clients that act through remote access of a server. They typically do not have hard drives, memory, or fans. Thick clients are clients that operate more individually and do not require a server to store information for them. They contain their own hard drives, memory, and fans, while allowing for their own operating system, storage, and utilization without necessarily having access to the internet.

4. What are the important factors when selecting a power supply?

It is important to consider the size, amperage, protection, and efficiency of the power supply. The power supply is a terribly important aspect of a machine, and should not be carelessly chosen.

Lab Journal - Picking Parts:

1. When selecting a CPU, what are 2 specifications that might prevent compatibility with software?

It’s imperative that you use the same BIOS generation in both the motherboard and the CPU, otherwise they will not properly interact. It is also important to consider the socket size of the CPU when choosing a motherboard, as this will prevent the CPU from fitting into the motherboard. 

2. Name 2 factors that might limit which Graphics Card (GPU) you might select?

You must have a power supply unit that outputs enough power to support the entire machine as well as the graphics card. Along with this, you must ensure that your case will be able to fit your graphics card, as this can prevent you from choosing a card that is bulky.

3. When selecting a case, name 3 factors to consider?

You must consider the form factor of the case which allows for the motherboard to sit in the case correctly, there must be an appropriate amount of area to add cooling for the case, and there must be enough internal drive bays for you to place HDDs (if you plan to do so).

Lab Journal - Hardware Compatibility:

1. What are case form factors and list three.


Case form factors are the supported size of the motherboards of a case, along with how it is mounted inside the case. Three form factors include: mITX, mATX, and ATX.

2. What is a socket for the CPU list three types.


A socket is the size of the CPU that specifies what motherboards it can be used with. Three types of sockets include: LGA 1200, LGA 1151, and socket AM4.
3. What is a heat sink.


A heat sink is a device that allows for the passive cooling of an object through the dissipation of heat through air and/or some other medium.

4. With respect to computers, what is a chassis?


The chassis is the case of a computer that holds every piece of hardware within.

5. When building a computer, why is electrical power considered and how is it measured?


Electrical power is considered because if your computer doesn’t get enough power, it may shut down. On the contrary, if it gets too much, it may short circuit. It is measured in Watts and the Power Supply Unit is what regulates this energy.

Lab Journal - System Admin Tools:

Tools used and their functions include:
1. PsInfo - gathers information about the local and/or remote systems
2. PsList - can list a variety of sensitive detail about the system
3. Disk Usage - reports the disk space usage for the directory you specify
4. Bginfo - automatically displays relevant information about a Windows computer on the desktop's background
5. Diskview - shows you a graphical map of your disk, allowing you to determine where a file is located or, by clicking on a cluster, seeing which file occupies it
6. Psloggedon - displays both the locally logged on users and users logged on via resources for either the local computer, or a remote one


Lab Journal - System Admin - Event Viewer and Task Scheduler:

1. Explain how someone might use the Task Scheduler maliciously. 


Someone may install malicious software onto your computer that remains dormant until it is called to start by the scheduler.

2. How might the Event Viewer be useful when investigating a security incident?


Not only does the Event Viewer provide a list of every single item matching the associated description, it provides the time the process or event happened too. This can help identify exactly when a security incident occurs.


Reading Journal - Networking:

1. Network Topology: the overall landscape of all of the devices in a network and how they are connected to each other
2. LAN: A network localized in a building, small group of buildings, or some small area
3. WAN: A network encompassing multiple towns, cities, or anything spanning a large area
4. OSI Model: The OSI model is a theoretical model where the process of communication between networks are divided into layers of protocols
5. MAC Address: The media access control (MAC) address is unique to each and every device on a network. It is used for identification purposes on the network 
6. IP Address: IPv4 and IPv6 are identifying addresses for each and every device that has access to a network. IPv4 is an outdated system that can only encompass a relatively small number of devices (~4.3 billion devices), whereas IPv6 can hold trillions more devices

Lab Journal - Networking #2

Process Name: Lists the name of the running process

Process ID: The unique number given to the running process used for identification purposes

Protocol: Shows the protocol the process is using - will be either TCP or UDP

State: Displays the current state of the process, including but not limited to ESTABLISHED, CLOSED, and LISTENING

Local Address: Displays the IP address of the local network that acts as the host connection for everything else to filter through

Local Port: The local port is the port that the network is hosted through

Remote Address: The address of the remote computer that the host computer is accessing

Remote Port: The port of the remote computer that the host computer is accessing

Create Time: The date and time that the process was created

Module Name: The name of the program

Sent Packets: The amount of packets that have been sent to the program


Lab Journal - Input/Output 2:

Explain how these tests might help troubleshoot system performance.

1. iotop

The iotop command can used for troubleshooting problems involving the disk and its usage.

2. ioping

This command returns the latency of the disks in the machine.

3. iostat

This commands runs a test that views the physical and logical devices connected that use an I/O stream.

4. sysbench

Allows for the benchmarking of certain hardware or software like the cpu or memory.

Lab Journal - Input/Output 1:
Define or explain the following:

1. Performance Monitor


Performance monitor is the application that monitors plenty of the systems fundamentals like the CPU performance and memory, and displays their performance over time in a graph.

2. Interrupt Requests


Interrupt requests are used in order to temporarily halt a process, allowing for a more important process to be run in the meantime.

3. I/O port


The computer I/O ports are typically located the backend of the machine, and allow for outside information transported via hardware into the machine.

4. What are counters used for?


Counters are used to measure how many times a certain event has happened.

5. What is a Data Collector Set and how might it be used?


A Data Collector Set is an organized collection of the performance of a machine. They can be scheduled allowing for collections of data at certain times.

Reading Journal - Scripting:

**Operating systems** are used as the bridge between the hardware and software, and the bridge between the user and the computer. They allow for (typically) easy access to the insides of the computer, such as files stored on the drives, or the performance of the software.

**Command prompts** are the text that shows up when the computer anticipates the user to type a command. They are entered via text.

The **desktop** of a computer is where the user interacts with the operating system. It is the main piece of the GUI, or graphical user interface.

**Powershell** is a form of command line interface limited to Windows devices that helps those involved with commands to automate functions by utilizing scripts.

A **root directory** is the source of all files on a disk. There can be multiple root directories on a computer so long as you have multiple drives. The initial root directory of any given pc is the C drive, otherwise known as C:\

Lab Journal - Scripting #1

Cmdlets are commands native to PowerShell, and they’re named in a ‘verb-and-noun’ pair.

When creating PowerShell scripts, you need to add the “.ps1” extension at the end.

Adding a variable to a script allows you to integrate user input.

Lab Journal - Scripting #2

Bash files use the “.sh” extension, while python files use the “.py” extension.

Bash files must start with “shebang”.

The “#” symbol is used to comment out lines of code, allowing for context to be written into your code.

It is necessary to include python3 before the script name because Linux’s default file executable is bash, and the “python3” lets Linux realize that you are trying to execute a python script.

Lab Journal - Linux Lab

1. The ‘make’ command allows for an executable to be created, compiling the file too.

2. It is helpful for the source code to be available because anyone who discovers an error and has the knowledge to fix it has the ability to do so.

3. Source code is the initial code written for the process to function. The source code for Linux is publicized, and therefore anyone can access it and make any changes they desire.

4. A binary is a file that can be run by the computer that has previously been compiled.

Lab Journal - File Permissions

1. The ‘read’ permission protects the confidentiality of files. When it is not permitted, the user cannot access what the file says.

2. The ‘write’ permission will protect the integrity of files. Without the write permission, one cannot edit what the file says.

3. Without preventing users from running certain programs and scripts, the availability of a system can be compromised through potential malware and/or viruses that could be accidentally installed.

Lab Journal - Hacking your MAC:

1. For your MAC address, the Hexadecimal number system is used.

2. When a MAC address is stored on a ROM, it cannot be changed because it is hardcoded into the hardware of the device.

3. If someone were to hack their MAC, their IP address would most likely be used as an identifiable trace left behind.

Lab Journal - Cracking Passwords:

1. The ‘zip2john’ command is a stock command for Kali that decodes the hash of a zipped file, storing it in plain text in another file.

2. The ‘john’ utility is the actual cracking command that determines a password with a matching hash of the file with the plain text hash.

3. The most obvious factor that affects the speed of a password being cracked is the length.

Final Journal:

Data Types and Representations:
* Computers need a simple language to understand what we want them to do. Thus, binary, a system of switches to be either considered on or off, was born. It uses a base-2 system - 0 and 1. Hexadecimal is another language that computers understand utilizing a base-16 system - 0 through 9, and A through F. Boolean Values are similar to the binary representation system, however instead of 0 or 1, it is represented as ‘True’ or ‘False’.

Processors:
* Processors are one of the vital components of the system. They process the instructions and data that is necessary for a system to run. To run, it needs electricity in pulses that are pulsed through the system by the clock, and are measured in Hertz. Producing these pulses generates heat that must be cooled. Cooling processes like fans or heat sinks allow for a better dissipation of heat.

Processes:
* A process is any sort of instance that is handled by the CPU. Processes must be managed by the CPU, hence the name of process management. Process management involves not only the prioritization of certain tasks but also the communication between processes and hardware, resource rationing, and more. On top of this, process scheduling allows for a queue to be created of processes that will be completed.

Secondary Storage:
* Secondary storage such as a disc drive is utilized in order to allow more information to be stored on the machine. Volumes are the general title for any storage, as they are a logical unit identified by and interacted through the operating system. A partition is a drive that has been split to create multiple storage areas.

System Integration:
* The integration of a system is the process of connecting and making the pieces function together as a whole. In order to integrate successfully, the hardware must all be compatible with one another, such as the CPU being a different size than the motherboard allows, or the chipset of the RAM not compatible with the CPU. RAM or random access memory is the active storage of information that is forgotten when the PC is powered off. It must have a suitable speed that the CPU can handle in Hertz.

System Administration Tools:
* System tools are necessary to troubleshoot and maintain the computer. Task manager is the tool that shows the allocation of the CPU, GPU, discs, and network, and memory. Task scheduler is another important tool that can be useful in scheduling tasks for recurring or specific dates and/or times.

Input / Output:
* Input/output is the process of taking information via external input to deliver some form of output. Keyboards, mice, and microphones are all versions of input that the computer must work with. Data transfer for I/O is limited to serial and parallel communication, where serial transfers the information in succession with each bit of information, and parallel allows for data to be transferred all at once through multiple wires.

Networking:
* To be networked is to be woven together in order for everything to be connected to one another. This can be exemplified by a WAN, or wide area network like a service provider. Obviously, computers of all kinds need some sort of identification, which can come in the form of an IP address. IP addresses are numbers given to devices in order to provide some form of address system on the internet.

Scripting:
* Scripting is the process of writing code that can be executed by the computer. Command line interfaces are direct routes to the computer via text, however you must be familiar with the commands that the computer understands. There exist multiple languages that computers understand, such as Python, C++, Powershell, and Maya to name a few.

Linux:
* Linux is a very popular operating system that is utilized by plenty of devices and websites across the globe. Its performance is higher than most others and is free to use. Linux by itself is technically a kernel of an operating system, but is commonly referred to as an operating system when combined with GNU (aka GNU/Linux). Linux is open source and allows for ‘distributions’ of the kernel to be used and modified to any user’s will, so long as they can code it.

Security:
* For a computer to be secure is for information to be preserved and protected. This is important because sensitive information may be accessed by unwarranted individuals. For this to happen, there must exist a weakness or vulnerability in the security. Firewalls are one way to increase security of a computer. They filter through and block the flow of information from the internet. Another form of security is software that actively searches for malware such as Microsoft Defender.

Digital Forensics:
* The process of tracking the events of the past through digital footprints is digital forensics. Digital footprints do exist, but can be made difficult to track since the data left behind does not always exist. For example, devices may save the websites you’ve been to or what apps you’ve opened. Investigations can be conducted through a variety of means, but the most iconic is that of hacks wherein a system has been abused by a vulnerability and the data left behind can be used to track the suspect.

