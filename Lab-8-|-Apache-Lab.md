## How to install Apache:

In order to install and run Apache you need to install http. To do so, type in the following command:

`yum install httpd` (add `sudo` before yum in you're not root/don't have permission to install).

Once installed, you'll need to enable it by typing:

`systemctl enable httpd`

Once enabled, start httpd by typing in:

`systemctl start httpd`

To see if it's running, type in the command:

`systemctl status httpd` (Note: If the status is inactive, chances are you need to do a bit of configuration via firewall in order to get things up and running).

## Firewall CMD configuration:

In order to add ports 80/tcp & 443/tcp (or the HTTP and HTTPS defined services) to your firewall, open up the client in which you would edit firewall perms for a server (in my case Putty), and type in the following command:

`sudo firewall-cmd --permanent --add-port=80/tcp`

`sudo firewall-cmd --permanent --add-port=443/tcp`

Make sure you "reload" so that way the server can update the settings being applied:

`sudo firewall-cmd --reload`

if the response is somewhere along the lines of "success", it should be added. To double check the ports that you have added you could type in this command:

`sudo firewall-cmd --list-all`
