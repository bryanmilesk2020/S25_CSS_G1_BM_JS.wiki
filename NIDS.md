Welcome to the S25_CSS_G1_BM_JS wiki!

This project is about exploring Network Intrusion Detections Systems and popular software that is used to set up these systems.

# Software used 
## Snort
### What is Snort?
Snort is an open-source Intrusion Detection System. It uses a rule-based system while monitoring network traffic, and alerts or can block any suspicious traffic.
### Installation Process
 - One process that was used is gone over in this video: https://www.youtube.com/watch?v=j7Wapw3Gxvg&t=153s
 - Go to https://www.snort.org/
 - Download and install source code on https://github.com/snort3/snort3/releases or with git clone https://github.com/snort3/snort3.git on the terminal
 - Sign up/subscribe for a Snort account to pull in latest Snort rules
 - Open up terminal 
 - Go to https://github.com/MyDFIR/snort3-install-guide/blob/main/Snort3-Instructions.docx , click on code, and then click on 'View Raw.' This has the necessary steps to installing the pre-requisites for Snort. You can copy and paste each command line-by-line

### Configuration
 - Instructions entailed in snort-rules-setup.txt - sets up rules from pulledpork3
 - (in bash terminal) sudo nano /usr/local/etc/pulledpork3/pulledpork.conf
 - #change 'registered_ruleset = false' to equal true
 -  go to snort.org (need to have already sign up with an account) 
 -  find oinkcode 
 -  copy and passte oinkcode into pulledpork.conf
 - comment out blocklist_path variable if you don't plan to need it
 - comment out snort_path
 - comment out local_rules
 - (in bash terminal) sudo /usr/local/bin/pulledpork3/pulledpork.py -c /usr/local/etc/pulledpork3/pulledpork.conf
 - (in bash terminal) cd /usr/local/etc
 - (in bash terminal) sudo mkdir so_rules
 - go to snort.org, go to snort3 page and click on oinkcode documentation, scroll to find all the rules files they should be tar files. Look at latest one and copy the version number
 - (in bash terminal) sudo nano /usr/local/bin/pulledpork3/pulledpork.py
 -  paste version number to replace '<version>' in the RULESET_URL_SNORT_REGISTERED variable
 - (in bash terminal) sudo /usr/local/bin/pulledpork3/pulledpork.py -c /usr/local/etc/pulledpork3/pulledpork.conf 

### Testing Snort IDS
 - Instructions entailed in test.sh
 - Run test.sh, output should be snort3 detecting malware 

## Wireshark
### What is Wireshark?
Wireshark is an open-source packet analyzer that can display information about network packets. 
It captures, displays, and analyzes network traffic. With Wireshark, users can receive detailed information of capture packets.
### What can you do with Wireshark?
Wireshark is a supporting tool for network security and other IDS by: 
 -Provide detailed information on single or groups of packets.
 -Filtering data.
 -Monitoring live network traffic.
 -Highlights groups of packets.

This project uses Wireshark version 4.4.6
https://www.wireshark.org/

## Oracle VirtualBox
### What is Oracle VirtualBox
A virtualization software capable of emulating Operating Systems onto a host computer. 
### Purpose of using VirtualBox
VirtualBox is capable of running multiple virtual machines and can create screenshots or checkpoints which save everything within the machine, if needed to return to an earlier point in time.

This project uses VirtualBox version 7.0.6
https://www.virtualbox.org/wiki/Downloads