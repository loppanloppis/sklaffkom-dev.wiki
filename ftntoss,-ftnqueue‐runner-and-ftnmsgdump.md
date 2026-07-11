Here comes a brief explanation of these new SklaffKOM tools for connecting SklaffKOM to the FTN world.

Please note that only the .MSG format is supported, no JAM whatsoever. Sorry 😇.

# ftnmsgdump

Maybe categorizes as a ".msg single file reader". Does not import anything, or touch the SklaffKOM db in any way. Does nothing besides vewing a .msg file for human eyes, basically.

.msg files are not in plain text so the first thing I had to do was to understand how to "decode" them, so I built this tool in the process. Could be useful as a troubleshooting tool when setting up ftn in SklaffKOM but not necessary for the daily operation.


Compile with :

	cc -Wall -Wextra -O2 -o ftnmsgdump ftnmsgdump.c ftnmsg.c                   

Usage example :

	./ftnmsgdump /usr/local/ftn/echomail/FSX_NET/2.msg

# ftnqueue-runner

I ran into several issues with file permissions when trying to get outgoing echomail to work in SklaffKOM, because normal bbs users does not have write (or read) access to the SklaffKOM db directly, nor can the normal user run the necessary tools such as ftntoss.

I resorted to having a "queue-system". When a regular user make a post in an ftn conference, a reference to that post is put in a directory outside SklaffKOM's db. The necessary directories are automatically created when you first install SklaffKOM (sudo make installdb). However, current installs would have to create them manually, like so :

    sudo mkdir -p /usr/local/sklaff/ftnqueue/tmp
    sudo mkdir -p /usr/local/sklaff/ftnqueue/pending
    sudo chown -R sklaff /usr/local/sklaff/ftnqueue
    sudo chmod -R og-rwx /usr/local/sklaff/ftnqueue

_(assuming your sklaffdir is /usr/local/sklaff, that is...)_

ftnqueue-runner is a (pretty portable) shell script that picks up messages from this queue, and then launches ftntoss to export them to the appropriate echomail folder, as a new .msg message. Crashmail 2 will detect this new message and package it next time "crashmail SCAN" is run.

Must be installed in your crontab. Example :

	*/5 * * * * /usr/local/bin/ftnqueue-runner

# ftntoss

Ok so here's the big one.

This tool is similar to **newstoss** in the way it imports messages. 

Type ftntoss without passing an argument to get a glimpse of all available arguments. The important ones will be described below.

ftntoss picks up some configuration from sklaff.h, most importingly : 

	#define FTN_SPOOL   "/usr/local/ftn/echomail"

That's the directory where your echo areas live. Sklaff user must have write and read access to everything in it.

Other than that, it relies on your crashmail 2 config. And, ultimately, binkd.

**ftntoss is by design VERY verbose, so most errors should be easy to spot. And fix accordingly.**

ftntoss is responsible for both importing and exporting echomail to / from SklaffKOM. For this to work, crashmail 2 and binkd have to be setup and function properly.

First off you have to create the conference inside Sklaffkom, like so :  
  
	(Läsa) nästa text -> skapa möte

	Mötets namn: FSX_NET
	Typ av möte, (ö)ppet, (s)lutet, (h)emligt, (n)ews, (f)tn: f    

	Mötet FSX_NET skapat.

	Du är nu medlem i FSX_NET.

	(Läsa) nästa text -> 

We can now run :

	ftntoss --import-all FSX_NET

or 

	ftntoss --import-all FSX_NET --include-unsafe

_NOTE : you will probably want to use the --include-unsafe parameter always, as it imports all echomail regardless of broken metadata and such. I needed it to take caution while figuring out how threading, and the SklaffKOM database in general works. Honestly I'm still figuring it out, which is why the "safe default" stays for now :D._

If everything is setup right, ftntoss will look in the /usr/local/ftn/echomail/FSX_NET directory for new .msg messages.

To avoid having to put lots and lots of entries in the crontab, there's also :

	ftntoss --import-all-areas

or

	ftntoss --import-all-areas --include-unsafe

This will detect every ftn conference you have created in SklaffKOM, and import all messages from the appropriate echomail folders into SklaffKOM.

It obviously makes sense to put ftntoss in your crontab, in my case, I run it like so :

    0 9 * * * /usr/local/bin/ftntoss --import-all-areas --include-unsafe >/dev/null 2>&1

_Again, ftnqueue-runner is dealing with the exports, so a cron job is needed for ftnqueue-runner also, as described above._

Currently, we do not need to worry about the --export... parameters. They were mainly used for testing. But if you really want to create a test message with ftntoss, use the "--export-test (FTN-area)" argument and edit these defines in ftntoss.c accordingly :

	#define FTN_OUR_ZONE  21
	#define FTN_OUR_NET   3 
	#define FTN_OUR_NODE  242
	#define FTN_OUR_POINT 0

	#define FTN_HUB_ZONE  21
	#define FTN_HUB_NET   3
	#define FTN_HUB_NODE  100
	#define FTN_HUB_POINT 0
                                                                        
	#define FTN_LOCAL_ATTR 0x0100
	#define FTN_ORIGIN "Twilight Node"

This will create a new .msg file in the echomail area of your choice (such as FSX_TST).

"--export-one (FTN-area) (textnum)" is what ftnqueue-runner uses to actually send a SklaffKOM post out in the ftn-world. In its current form it's not meant to be used manually. Some time in the future we will get rid of the shell script and let ftntoss do it all, but that's not where we're at right now :). At least we're in a functional state, and I'm already a little afraid to touch anything (beside bug fixes) at this point haha.

Good luck!


***


# Tips and tricks

* There is a "packet debugger" available at https://clrghouz.bbs.dege.au/ , and I wouldn't have made it this far without it. During setup, disable binkd and let crashmail 2 run (crashmail SCAN), then find your outbound dir, extract the .sr* file and let the debugger work through your .pkt file. If all looks good there, your setup is perfect and your message should be well received out there.

## My working crontab :

	*/5 * * * * /usr/bin/crashmail TOSS SETTINGS /usr/local/ftn/etc/crashmail.prefs >/dev/null 2>&1
	*/5 * * * * /usr/bin/crashmail SCAN SETTINGS /usr/local/ftn/etc/crashmail.prefs >/dev/null 2>&1
	17 4 * * * /usr/local/sbin/binkd -P 21:3/100@fsxnet /usr/local/ftn/etc/binkd.conf >/dev/null 2>&1
	0 9 * * * /usr/local/bin/ftntoss --import-all-areas --include-unsafe
	*/5 * * * * /usr/local/bin/ftnqueue-runner

## My working binkd config :

	domain fsxnet /usr/local/ftn/outbound 21

	address 21:3/242@fsxnet

	sysname "Twilight Node"
	location "Sweden"
	sysop "Peter London"
	nodeinfo 115200,TCP,BINKP

	log /usr/local/ftn/log/binkd.log
	loglevel 5
	conlog 4

	inbound /usr/local/ftn/inbound
	inbound-nonsecure /usr/local/ftn/insecure
	temp-inbound /usr/local/ftn/temp

	minfree 2048
	minfree-nonsecure 2048

	try 10
	hold 10m
	send-if-pwd
	prescan

	#
	#Hub/uplink
	# Format:
	# node HUB_ADRESS@fidonet HOSTNAME PASSWORD
	#
	node 21:3/100@fsxnet n3.z21.bbs.dege.au my-session-pasword

## My working crashmail config :

	SYSOP "Peter London"

	LOGFILE "/usr/local/ftn/log/crashmail.log"
	LOGLEVEL 5

	DUPEFILE "/usr/local/ftn/log/crashmail.dupes" 20000
	DUPEMODE BAD
	LOOPMODE LOG+BAD

	MAXPKTSIZE 50
	MAXBUNDLESIZE 100
	DEFAULTZONE 21

	INBOUND "/usr/local/ftn/inbound"
	OUTBOUND "/usr/local/ftn/outbound"
	TEMPDIR "/usr/local/ftn/temp"
	CREATEPKTDIR "/usr/local/ftn/temp"
	PACKETDIR "/usr/local/ftn/outbound"
	STATSFILE "/usr/local/ftn/log/crashmail.stats"

	PACKER "ZIP" "/usr/bin/zip -j %a %f" "/usr/bin/unzip -j %a" "PK"

	AKA 21:3/242.0
	DOMAIN "fsxnet"

        ROUTE "21:*/*.*" "21:3/100.0" 21:3/242.0

	NODE 21:3/100.0 "ZIP" "my-packet-password" PACKNETMAIL AUTOADD
	DEFAULTGROUP A
	AREAFIXINFO "my-areafix-password" "" "" ""
	REMOTESYSOP "Deon George"

	NETMAIL "NETMAIL" 21:3/242.0 MSG "/usr/local/ftn/netmail"
	AREA "BAD" 21:3/242.0 MSG "/usr/local/ftn/echomail/BAD"

	AREA "FSX_GEN" 21:3/242.0 MSG "/usr/local/ftn/echomail/FSX_GEN"
	EXPORT %21:3/100.0
	GROUP A
	DESCRIPTION "fsxNet general"

	AREA "FSX_BBS" 21:3/242.0 MSG "/usr/local/ftn/echomail/FSX_BBS"
	EXPORT %21:3/100.0
	GROUP A
	DESCRIPTION "fsxNet BBS discussion"

	AREA "FSX_TST" 21:3/242.0 MSG "/usr/local/ftn/echomail/FSX_TST"
	EXPORT %21:3/100.0
	GROUP A
	DESCRIPTION "fsxNet test area"