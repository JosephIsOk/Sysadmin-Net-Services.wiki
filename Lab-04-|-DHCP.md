## Brief Introduction

For this lab, we learned how DHCP works as well as why it's important when it comes to networking (with clients).

## DHCP

DHCP (Dynamic host configuration protocol) is a protocol that assigns IP addresses to network devices on a LAN.

Here's an "imagery" example of how it works: A network device (computer, cell phone...) will request access to the network and request an IP address so that the router can send packets to the correct place. It's like a home address but in the case of DHCP the address has a "lease" time and can change or the address will be passed to another device if the old device's lease expires and is no longer on the network.

## Nano

Whenever you need to create/edit text files (and if the options' available to you), use Nano. I found it to be a lot easier to navigate/use than vi.

Example of opening a file using nano: `sudo nano /filepath`

Helpful commands when working with Nano:

ctrl + o = saves the file (make sure you hit enter).

ctrl + x = exits out of Nano GUI.

## ICMP

* Provides information that might be related to network issues. 

* It's a type of protocol.

This is what it looks like on Wireshark:
![ICMPExample](https://user-images.githubusercontent.com/70912131/153781849-4bae9ff5-edb3-48b1-8535-c4b380220607.PNG)

### ICMP Related Ddos Attacks

(Source: [Click Here](https://www.cloudflare.com/learning/ddos/glossary/internet-control-message-protocol-icmp/))

* ICMP flood attack - When the attacker tries to overwhelm the victims' system by sending loads of echo-request packets.

* Ping of death attack - Attacker sends a ping larger than the accepted maximum size of a packet to the victims' machine.

* Smurf attack - Attacker sends an ICMP packet with a spoofed source IP address. 

## DNS

* Type of protocol

* Matching hostnames to IP addresses

* (Fun Fact): Could be used for creating VPNs

This is what it looks like on Wireshark:
![image](https://user-images.githubusercontent.com/70912131/153782062-82a6205d-b57a-410f-a22b-3f34a4c2233b.png)

## TCP

* Type of protocol

* Dictates where data sent to your computer will go to. 

* TCP header’s minimum length is 20 bytes and maximum length 60 bytes (Source: [Click Here](https://www.educba.com/what-is-tcp-protocol/)). 

    * Source Port: It is 16-bit, and it identifies the application process’s source port on sending the device.
    * Destination Port: It is also 16-bit, and it identifies the application process’s destination port on receiving the device.
    * Data Offset (4-bits): It is 4 bits, and it mentions the size of the TCP header and data offset in the present packet in the entire TCP segment.
    * Reserved (3-bits): Everything is set to zero by default and is reserved for future use.

This is what it looks like on Wireshark:
![image](https://user-images.githubusercontent.com/70912131/153782262-a7ac31a8-8e74-4262-9c73-d58cbdc97b4a.png)