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
 - Create a Snort account: Go to [snort.org](https://www.snort.org/), register, and get your Oinkcode (used to download rules).

### Configuration
 - Instructions entailed in snort-rules-setup.txt - sets up rules from pulledpork3
 1. Edit PulledPork3 Config:
      - sudo nano /usr/local/etc/pulledpork3/pulledpork.conf
      - set: registered_ruleset = true
        oinkcode = YOUR_OINKCODE_HERE
      - Comment out the following lines if not used: blocklist_path
                                                     snort_path
                                                     local_rules
 2. Update Rule Version  
      - Open: sudo nano /usr/local/bin/pulledpork3/pulledpork.py
      - Replace this line: RULESET_URL_SNORT_REGISTERED = '' with RULESET_URL_SNORT_REGISTERED = 'VRT version number here'
 3. Run PulledPork3
      -  sudo /usr/local/bin/pulledpork3/pulledpork.py -c /usr/local/etc/pulledpork3/pulledpork.conf
 4. Create necessary directories  
      - cd /usr/local/etc
        sudo mkdir so_rules


### Testing Snort IDS
 - Instructions entailed in test.sh
 - Launch snort: sudo snort -c /usr/local/etc/snort/snort.lua -i eth0 -A alert_fast  (replace eth0 with your own monitored network interface)
 - Run test.sh: chmod +x test.sh
                ./test.sh
 - If everything is working, you should see alerts generated in: /usr/local/var/log/snort/alert_fast.txt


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

### System requirement
Requirements: ​​

- CPU supports virtualization​​
- Minimum of 8 GB of physical memory (16 GB recommended). ​​
- 80 GB of disk space. ​​
- Compatible with Windows 8, 8.1, 10, Linux and MAC 10.15,11,12. ​

This project uses VirtualBox version 7.0.6
https://www.virtualbox.org/wiki/Downloads