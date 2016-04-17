Avoid browser certificate warnings

To avoid any browser warnings regarding self-signed certificates, you should own a Domain. For my scenario I created a new subdomain "hotspot.example.com". The A record just points to my server where I’m hosting a Website.
Get/Create a SSL Certificate

Create a valid(signed) SSL Certificate for your domain (hotspot.example.com). I recommend Let’s Encrypt for that.

After you got your private key and certificate for your domain, transfer (via scp or ftp) it to your kotavilage-hotspot installation. Move the key to /etc/ssl/private/ and the certificate /etc/ssl/certs/.
Local DNS / hosts file

Edit your /etc/hosts file to match the CN name of your certificate. (hotspot.example.com) Your file should look like this now:

127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters

127.0.1.1       raspberrypi
10.1.0.1        hotspot.example.com hotspot
IPOFMYDOMAIN    example.com #just to make sure, your website can be reached.

Apache Config

NameVirtualHost hotspot.example.com:443
<VirtualHost hotspot.example.com:443>
.
.
.

Coova Chilli

Add to your /etc/chilli/config and restart chilli.

HS_UAMUISSL=on
HS_REDIRSSL=on
HS_SSLKEYFILE= /path/to/private_key
HS_SSLCERTFILE=/path/to/cert
.
.
.

Javascript

Edit /usr/share/kotavillage/www/uam/js/jqchilli.js to use https and change hostname and port to 4990.

-var urlRoot = 'http://' + chilliController.host + ':' + chilliController.port + '/json/'; // TODO make this dynamic
+var urlRoot = 'https://' + chilliController.host + ':' + chilliController.port + '/json/'; // TODO make this dynamic

