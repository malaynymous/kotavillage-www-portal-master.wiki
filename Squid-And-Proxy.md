The KotaVillage Hotspot installs the Squid 3 proxy server for a number of the reasons. One of the purposes is to log what sites a user visits, which can be seen as part of the session information. Another purposes, if desired, is to cache content to reduce overall bandwidth usage. By default, caching is disabled.
Modifying Squid 3 settings

To modify the Squid 3 settings, you can add config files to the /etc/squid3/kotavillage.conf.d/ directory. Any files in here will be read by the squid config file. This include is done during the ACLs section of the main squid config file, allowing you to create ACLs that block or allow, as ACLs are processed in the order they appear.
Caching

See the cache_dir directive for enabling caching. Put your cache_dir line in a new file in /etc/squid3/kotavillage.conf.d/ so it won't be overrideen an next upgrade. Caching is disabled by default as the KotaVillage Hotspot is installed on a variety of systems, including embedded devices.
squidGuard

An example config file for using squidGuard

/etc/squid3/kotavillage.d/sguard.conf

url_rewrite_program /usr/bin/squidGuard -c /etc/squidguard/squidGuard.conf
url_rewrite_children 2

Then configure squidGuard as you normally would.
Dansguardian

Dansguardian is a little harder to setup. Basically, you do a normal Dansguardian setup, but then need to modify the iptables rules. Assume that Squid listens on port 3128, and Dansguardian on 8080.

The existing rules in /etc/chilli/ipup.sh are:

ipt -I PREROUTING -t mangle -p tcp -s $NET/$MASK -d $ADDR --dport 3128 -j DROP
ipt -I PREROUTING -t nat -i $TUNTAP -p tcp -s $NET/$MASK ! -d $ADDR --dport 80 -j REDIRECT --to 3128

These need to become:

ipt -I PREROUTING -t mangle -p tcp -s $NET/$MASK -d $ADDR --dport 3128 -j DROP
ipt -I PREROUTING -t mangle -p tcp -s $NET/$MASK -d $ADDR --dport 8080 -j DROP
ipt -I PREROUTING -t nat -i $TUNTAP -p tcp -s $NET/$MASK ! -d $ADDR --dport 80 -j REDIRECT --to 8080

Any changes to this file will be overriden when you next upgrade the kotavillage-coova-chilli package, so make sure you keep a copy.

Future work will include a script that allows you to get the username and group in Dansguardian/Squid so you can do filtering based on user or group