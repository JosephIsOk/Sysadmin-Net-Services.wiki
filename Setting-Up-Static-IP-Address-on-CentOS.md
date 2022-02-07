Before you proceed to set it up, make sure you have the following info handy:

* IP Address

* Net Mask

* Gateway

* DNS

(The following are ones in which you can just come up on the spot).

* Domain Name

* Host Name

I personnally prefer using the nmtui method which is as follows:

* Type and enter `nmtui`

* Select "edit a connection"

* Select "ethernet"

* Go down to IPV4 address and change it from "Automatic" to "Manual". Once done select "Show" next to IPV4 address

* From there, enter the correct details mentioned at the start of the article in their respected categories (Gateway goes in gateway, IP Address goes in Address, etc.).

* Once done filling out the details, make sure that there's an 'x' next to "Automatically Connect". Select "OK" at the bottom right.

You should have an IP Address now set on CentOS.

