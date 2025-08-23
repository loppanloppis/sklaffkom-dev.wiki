**OBS** detta är ***dina*** inställningar, jag har ju redan fått motsvarande av dig som verkar funka (eftersom du får artiklar av mig ;)). 

Men dubbelkolla gärna så allt stämmer här hos dig :

/usr/local/news/etc/incoming.conf :

	streaming:          true   # Streaming allowed by default.
	max-connections:    8      # Per feed.

	peer ME {
	  hostname:         "ditt-hostname, localhost, 127.0.0.1, ::1"
	}

	peer sklaff.dev {
    hostname: news.sklaff.dev
	}

/usr/local/news/etc/innfeed.conf :

	peer sklaff.dev {
    ip-name:        news.sklaff.dev
    port-number:    119
	}

/usr/local/news/etc/newsfeeds :

	sklaff.dev/news.sklaff.dev\
  	 :*,@*.bina*,@*.bain*,@*.dateien*,@*.pictures*,!local*,!junk/!local\
 	  :Ap,Tm:innfeed!

	innfeed!\
     :!*\
     :Tc,Wnm*:/usr/local/news/bin/innfeed -y



Kan det vara något jag missat i *mina* inställningar? Jag tror inte det - eftersom jag kan skicka till dig, samt ta emot ifrån min andra inn-server, jag kan dessutom logga in på din news-server utan credentials sålänge jag gör det från sklaff.dev. Så jag förstår inte vad som kan vara fel. Men släng gärna ett getöga här att det ser rimligt ut :D :

incoming.conf :

	peer sklaffkom.se {
    hostname: news.sklaffkom.se
	}

infeed.conf :

	peer sklaffkom.se {
    ip-name: news.sklaffkom.se
	} 


newsfeeds :

	sklaffkom.se/news.sklaffkom.se\
       :*,@*.bina*,@*.bain*,@*.dateien*,@*.pictures*,!local*,!junk/!local\
       :Ap,Tm:innfeed!

	innfeed!\
     :!*\
     :Tc,Wnm*:/usr/local/news/bin/innfeed -y










&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

- - - - - - -


# KLART SLUT

- - - - - - -


# Inga förändringar nedan, men behåller det i dokumentationssyfte :) :


Mycket i newsfeeds-filen är ju helt obegripligt, men detta ska iallafall fungera. Får fördjupa oss i det senare :).

Vi skapar ett par gemensamma grupper :

	su news -c "/usr/local/news/bin/./ctlinnd newgroup swnet.sklaff.bbs"
	su news -c "/usr/local/news/bin/./ctlinnd newgroup swnet.sklaff.amiga"
	su news -c "/usr/local/news/bin/./ctlinnd newgroup swnet.sklaff.linux"
	su news -c "/usr/local/news/bin/./ctlinnd newgroup swnet.sklaff.freebsd"
	su news -c "/usr/local/news/bin/./ctlinnd newgroup swnet.sklaff.sklaffkom"
	su news -c "/usr/local/news/bin/./ctlinnd newgroup swnet.sklaff.test"

	

Beskriv dessa :

su news -c "/usr/local/bin/nano /usr/local/news/newsgroups

	swnet.sklaff.bbs        Allmäna diskussioner om främst Svenska BBS'er
	swnet.sklaff.amiga      Allt om Amiga
	swnet.sklaff.linux      Linux-disksussioner
	swnet.sklaff.freebsd    Snack om FreeBSD
	swnet.sklaff.sklaffkom Rörande utvecklingen av bbs-programmet SklaffKOM
	swnet.sklaff.test	    Här går det bra att testa saker hej vilt


Grupperna ovan ska då synka mellan din och min server utan någon mer åtgärd. Tror jag. OBS bara nya inlägg skickas - vill man ha äldre artiklar också sparade hos sig så är det fortfarande pullnews som gäller.