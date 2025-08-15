OBS detta är hur *du* behöver konfigurera incoming.conf, infeed.conf och newsfeeds - och jag behöver motsvarande info från dig så jag kan konfigurera mitt på samma sätt (fast med adressen till dig) :).

su news -c nano /usr/local/news/etc/incoming.conf

	peer sklaff.dev {
        hostname: news.sklaff.dev
	}	

su news -c nano /usr/local/news/etc/innfeed.conf

	peer sklaff.dev {
        ip-name:        news.sklaff.dev
        port-number:    119
	}

su news -c nano /usr/local/news/etc/newsfeeds

	eternal-september/eternal-september.org\
       :*,@*.bina*,@*.bain*,@*.dateien*,@*.pictures*,!local*,!junk/!local\
       :Ap,Tm:innfeed!
	innfeed!\
         :!*\
         :Tc,Wnm*:/usr/local/news/bin/innfeed -y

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
	swenet.sklaff.sklaffkom Rörande utvecklingen av bbs-programmet SklaffKOM
	swenet.sklaff.test	    Här går det bra att testa saker hej vilt


Grupperna ovan ska då synka mellan din och min server utan någon mer åtgärd. Tror jag. OBS bara nya inlägg skickas - vill man ha äldre artiklar också sparade hos sig så är det fortfarande pullnews som gäller.