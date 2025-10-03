BBSLink is a free-to-use InterBBS-like games server with impressive stats (and an impressive list of games):

	BBSlink Stats
	Registered systems: 728
	Total number of connections: 266,015
	Active systems:
	140 (last 90 days)
	55 (last 7 days)
	27 (last 24 hours)
	

Info for SysOps, check : 

	https://www.bbslink.net/sysop.php
	
Games list : 

	https://www.bbslink.net/doors.php 		

Let's be honest - no matter how great unix is, when it comes to BBS Door games, DOS is king.

We can, of course, use dosemu for this, and call the appropriate DOS game as an external command to our BBS, but we'd be lucky if we'd get more than a handful active players in our favourite games.

Instead we can play together with 139* other systems from all over the world. Imagine doing this in 1993? :O

There are some drawbacks :

* These games are launched through a shaky telnet connection and ANSI is not always displayed perfect in all terminals
* Not all games work. I have reported this to the developer (and offered help), but he probably has a life and have not had time to respond yet. We'll see!

# How to get started :


Sign up your BBS at : 

	https://www.bbslink.net/apply.php

Mike will get back to you in a couple of days with your authorization code and links to where you download your client. These links I think he wants to keep secret, however, there's a python3 client available for Linux (and probably FreeBSD - if not we'll fix it) so I picked that one.

Once we have python3 installed (depends on your system), we can download bbslink3.py from the link Mike will give you once you are registered.

You'll need to add your authorization codes (again, provided by Mike once he sees your application) and add them to bbslink3.py.
For convenience I renamed the script to bbslink.py, and if I remember correctly also did chmod +x on it.

The syntax is :

	./bbslink.py <doogame> <userid>

On some systems you may have to :

	python bbslink.py <doorgame> <userid>

I happen to know that my userID is 1000, because I was the first registered account on this machine. I can confirm this with command "id" :

id peterlondon  

	uid=1000(peterlondon) gid=1000(peterlondon)
uid is, obviously, the relevant part.

A good start is 

	./bbslink.py test 1000


If all goes well, your output should be similar to this :

	[BBSlink.net] Loading, please wait...


	Connected
	---------
	Current User: chimia1000
	BBS Name: Chimia BBS
	BBS IP Address: xxx.xxx.xxx.xxx
	
	Date/Time: Thu Sep 25 2025 17:51:32

	Press [RETURN] to quit back to BBS...Connection closed by foreign host.

Assuming we'll made it, it's time to try out some games!

If we don't want to call the games directly, we can also do :

	./bbslink.py menu 1000


But launching the games directly is more convenient when used with a BBS, so I'll put them here (I don't think they're as secrets as the script, correct me if I'm wrong Mike).

Example for launching Legend of the red dragon :

	./bbslink.py lord 1000

Full list of accepted codes below :

# System door codes :

A menu of all games can be accessed with the command 'menu'

	Door code: menu

Sysop test command

	Door code: test

# The games

Legend of the Red Dragon  

	Door code: lord

Legend of the Red Dragon II: New World

	Door code: lord2

MZK LORD

	Door code: mzkl

Operation: Overkill II

	Door code: ooii

Trade Wars 2002

	Door code: tw

Planets: The Exploration of Space

	Door code: teos

Global War

	Door code: gwar

Global Backgammon

	Door code: ggam

Usurper

*My test results : A little shaky ANSI but works. You may want to tweak your ANSI settings because some lines simply don't show on all color schemes (too dark text on black background)*

	Door code: usrp

Barren Realms Elite

	Door code: bre

Falcon's Eye

	Door code: falc

Falcon's Honor

	Door code: fhon

The Arcadian Legends

	Door code: arcl

DoorMUD

	Door code: dmud

Pimp Wars

	Door code: pimp

Lunatix

	Door code: luna

Netrunner

	Door code: netr

Assassin

	Door code: assn

BBS Crash

	Door code: bbsc

Virtual Sysop

	Door code: vsys

The Pit

	Door code: tpit

Bordello

	Door code: bord

Junkyard

	Door code: junk

Murder Motel

	Door code: mmot

Darklands

	Door code: dark

Hackin' Crackin'

	Door code: hack

Mega Slots

	Door code: mega

Fresh Water Fishing Sim

	Door code: fish

Lemonade

	Door code: lmon

Dungeon Master

	Door code: dmas

BCR Games Server

	Door code: bcr

Legion

	Door code: legn

Darkness 2.0 *** NEW ***

	Door code: dkns
	
	
	
	


# Important

To get proper handling of IBM-characters (so that ANSI is displayed correctly) I know of two solutions. Either enable IBM CP 437 in your terminal before you launch the bbslink-script. This is probably the cleanest way to do it, but not very convenient, since your go-to terminal most likely do something else than CP437. Unless you're still on DOS ;).

Another way is to use the excellent cp437 wrapper (converts CP437 on the fly to UTF-8), that works fine on both Linux and FreeBSD, just clone this repo and type "make" (Linux) or "gmake" (FreeBSD) :

	got clone https://github.com/keaston/cp437
	cd cp437
	make / gmake
	
Copy the binary to a location that makes sense, I suggest /usr/local/bin :  

    sudo cp cp437 /usr/local/bin  

Let's try out Lord of the red dragon and enjoy the beautiful ANSI :

	cp437 ./bbslink.py lord 1000
	
	

So, now with BBSlink up and running, we can integrate it with Sklaffkom.

The integration itself needs more work. Much more work. But here's what you need to do to prepare any Sklaffkom installation :

* Create a new subdir in your doordir. It's defined in sklaff.h, but I really recommend that you stick to the default /doors. 

So,

	sudo mkkdir-p /doors/bbslink
	
	
	
	
Copy your (renamed) bbslink.py script to that directory 

	sudo cp bbslink.py /doors/bbslink
	

It's probably wise to let sklaffuser be the owner and set generous permissions :

	sudo chown sklaff:sklaff -R /doors/
	sudo chmod 775 -R /doors
	
	


If you're on the latest Sklaffkom-codebase (v1.33beta9 or above)
you can now run the game from your bbs with the command

	bbslink usurper
	
	
	
If the game seems stuck - it's because the first "Press a key"-prompt is displayed in a almost black font on black background. This is a bug that I will propose a fix for. For now just remember to hit a key two times. Then you will get to the game's main manu.

Sklaffkom is wise enough to know that if you have UTF-8 enabled it will wrap the game in the CP437 program we just installed.

But not all games uses CP437, so there are still tweaks needed.

Also, launching a game with "BBSlink usurper" is not great either.

Two options for the future (once we know if we even want to keep this feature) would be ether the command "Play Usurper", or just "Usurper".

We'll see.

That's it for now, updates coming as progress is being made to the intergration.