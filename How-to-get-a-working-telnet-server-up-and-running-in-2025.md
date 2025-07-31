There are (surprisingly) many ways to get a working telnet server these days. The default way of doing it back in the day was by using a "super server", normally in the form of inetd which now is considered obsolete - today we run servers in a different way.

Inetd had a successor - xinetd - which is almost as obsolete, but it's what we'll use today to get a stable and functional telnet server. It has a couple of features we want, that inetd is lacking.

First we need to install the packages :

Debian :
		
	sudo apt install xinetd telnetd  

FreeBSD :

	sudo pkg install xinetd telnetd

Then we create a minimal, but working configuration for telnet :

	sudo nano /etc/xinetd.d/telnet

Paste the following content

	 service telnet
    {
        socket_type = stream
        protocol = tcp
        wait = no
        user = root
        server = /usr/sbin/telnetd
        server_args = -h
	disable = no
        banner = /etc/telnet_banner
    }


The server argument "-h" hides kernel info, hostname and tty to the user at the login prompt, which I recommend.

You will want to display your BBS logo before login, which is the purpose of /etc/telnet_banner. Create that file (sudo nano /etc/telnet_banner) and edit it to your heart's content ;).

You may want to tweak xinetd's settings too, but the default values should be fine as a start :

Debian : 

	sudo nano /etc/xinetd.conf 

FreeBSD :
	
	sudo nano /usr/local/etc/xinetd.conf

We probably should restart xinetd now :

Debian : 

	sudo systemctl restart xinetd

FreeBSD : 

	sudo service xinetd restart

Unless you got an error, we should be fine. If you got an error you can check the status and try to correct whatever is faulty :

Debian : 
	
	sudo systemctl status xinetd 

FreeBSD :
 
	Not sure - check syslog or "sudo service xinetd status"

We can now do a local test :

	telnet localhost

If it shows your banner and asks you to login, we're good to go!

To allow for connections from the outside, don't forget to open up port 23 in your firewall.

Further configuration for Sklaffkom are already described in the excellent installation wiki :
	https://github.com/joacimmelin/sklaffkom-1.32/wiki/Install-Instructions

Step 10, 11 and 20 in particular.

Cheers