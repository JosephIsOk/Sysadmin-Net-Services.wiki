## Brief Introduction

In this lab we learned how to configure DNS (Domain Network Server) onto our virtual machines as well as what they are.

## DNS Record Types

* A  - Address Record used to resolve a name to an IPv4 address (the most common record)
* CNAME - Canonical Name Record used to alias one name to another
* AAAA - Address Record used to resolve a name to an IPv6 address 
* PTR - Pointer Record used to resolve IPv4 address to a name (inverse query)
* MX - Mail Exchange used to identify the email servers for a domain 
* SRV - Service locator used to locate services such as SIP servers, Conference Servers or other services

(CREDIT/SOURCE: Joe Eastman, Champlain College)

## Issues I Encountered

At some stage I encountered an issue where I was trying to open up the network adapter settings to see where the DNS server is pointing to. I was welcomed with this message:
![issue1](https://user-images.githubusercontent.com/70912131/151711732-5213167a-53af-4ccc-a729-ea3b8e63f975.PNG)

I tried to search up "Adapter settings" and see if I was able to change it from that method but then encountered this:

![issue2](https://user-images.githubusercontent.com/70912131/151711759-6def619d-abff-4f1b-b4d3-d796c6fa40a8.PNG)

The good news (or so I thought) is that the 2nd error message told me what I had to do in order to go ahead and check the ethernet settings.

I turned on network discovery and figured I'd be able to finally continue but I got brought to a page where it wasn't actually showing the ethernet adapter options but rather the network itself.
I decided to search up the issue to see if there's an alternative way to get to network adapter settings and with the help of: [Robert McMillen](https://www.youtube.com/watch?v=cdi4hplTRWs) I figured that I could just go to network and sharing center and then from there, to adapter settings.



