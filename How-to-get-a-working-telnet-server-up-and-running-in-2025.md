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

We probably should restart the daemon now :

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

If your purpose is to run a bbs of any kind I recommend you to create an empty file called ".hushlogin" and put in each user's home directory, easily achieved this way on Debian and FreeBSD :

	sudo -u <username> touch /home/<username>/.hushlogin

On Debian and probably most Linux flavours, this will make login completely silent (no more "Welcome to... after login).

FreeBSD might still run the "fortune" program just after login, because it's being called in each users' ~/.profile and ~/.login file. The quickest way to get rid of it is to just make the binary non-executable :

FreeBSD :

	sudo chmod a-x /usr/bin/fortune

Fortunately Linux users are unaffected by this plague, as far as I know.

Regardless of why you setup a telnet-server you probably don't want your users to login straight into your default shell, as in the case with SklaffKOM we have to add 2 new lines to /etc/shells :

	sudo nano /etc/shells    

Add /usr/local/bin/sklaffkom and /user/local/bin/sklaffacct at the end like so :
  
	# /etc/shells: valid login shells
	/bin/sh
	/bin/bash
	/usr/bin/bash
	/bin/rbash
	/usr/bin/rbash
	/bin/dash
	/usr/bin/dash
	/usr/bin/sh
	/bin/zsh
	/usr/bin/zsh
	/usr/local/bin/sklaffkom
	/usr/local/bin/sklaffacct
	
sklaffacct are for account applications so create a user with username and password "account" (konto for us Swedes) and set the shell to /usr/local/bin/sklaffacct like this :

Debian :
  
  	sudo chsh -s /usr/local/bin/sklaffacct account  
  
FreeBSD :

	pw usermod account -s /usr/local/bin/sklaffacct

User applications will (by default) be logged in /usr/local/sklaff/etc/acctlog as well as sent by local mail to your default "sklaff"-user.

For all your users' you want to set the shell to /usr/local/bin/sklaffkom. This will keep your telnet connection a tiny bit less insecure.

If you're on FreeBSD, don't forget to also add a .plan file in each user's home directory :

	sudo -u <username> touch /home/<username>/.plan

Further configuration for Sklaffkom are already described in the excellent installation wiki : https://github.com/joacimmelin/sklaffkom-1.32/wiki/Install-Instructions

Step 10, 11 and 20 in particular.

Cheers