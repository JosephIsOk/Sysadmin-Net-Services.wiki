## Description

For this activity, I temporarily set the internet access to static (so that way my client could still be connected while I'm fixing the DHCP server), added roles to server FS01 via server manager (both getting DHCP installed as well as installing remote access features). Then manually setting up the DHCP via typing in the required details for DNS, Gateway and Scope.

## Temporary Fix - Setting Internet to Static

To do so, right click your network -> Open Network and Internet Settings -> Change Adaptor Options -> (Right click the internet you want to set to static) select properties -> Click on Internet Protocol Version 4 and select properties ->  
select Use the Following IP address and Use the Following DNS server addresses and fill out the empty boxes. Once done hit "OK" and you should now be using a static address.

## Getting things Installed

To make sure you have DHCP installed to the server, go into server manager -> DHCP -> right click the server you want to check -> select "Add Roles and Features":

![showcase3](https://user-images.githubusercontent.com/70912131/159519263-7c86bb3d-4ebb-4883-b984-7497c6a2616b.PNG)

From there click next until you come across server roles. It should look something like this:

![showcase1](https://user-images.githubusercontent.com/70912131/159518289-af203185-f17c-4727-8cf7-934ba5559d45.PNG)

If the box is blurred out like the following image, great! It means that it's already installed. If not, check the box and get it installed.

The required features should be installed if you already have the DHCP Server role installed but just to be on the safe side, head on over to Features and see if "Remote Server Administration Tools" and everything underneath is checked. Should look something like this:

![showcase3](https://user-images.githubusercontent.com/70912131/159518908-c53ccc19-28b7-462a-8ea0-689c6c6e3687.PNG)

## Configuring DHCP

Once you know things are installed, in the server manager -> DHCP, right click the server and select DHCP Manager:

![showcase3](https://user-images.githubusercontent.com/70912131/159520571-8ae80449-4fc8-44b3-b06a-6dd5d92480a7.PNG)

### Setting up a Scope

The following article was really helpful to me when it came to setting up a scope. It's easy to understand/follow: [Click Here!](https://adamtheautomator.com/dhcp-scope/)

### Setting up a Default Gateway

In order to add a default gateway for DHCP, expand the scope tree and right click scope options -> configure options.
Select 003 router and type in the default gateway address you want to set the DHCP to.

Source: [Click Here!](https://www.pctips3000.com/add-default-gateway-information-to-dhcp-in-windows-server-2008/)

