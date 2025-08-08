Prerequisites :

* An INN news server that's relatively well configured (at least starts)
* Sudo
* A cli client such as tin/rtin (recommended - sudo pkg install tin)
* Probably a domain or at the very least a subdomain
* FreeBSD 14.x

By default, our news server is wide open when accessing from localhost, but closed to the public.

To enable public access we must configure an authentication mechanism - we will do this later in this post, but for now we only want Sklaffkom user to be able to post in our own, local newsgroups (again, later we will enable public access for these groups as well).

We create two new newsgroups :

	su news -c "/usr/local/news/bin/./ctlinnd newgroup sklaff.swe.bbs"
	su news -c "/usr/local/news/bin/./ctlinnd newgroup sklaff.swe.amiga"

We also want to add a description to these :

`su news -c "nano /usr/local/news/db/newsgroups"`

Just add them at the bottom like so :

	control		Various control messages (no posting).
	control.cancel		Cancel messages (no posting).
	control.checkgroups	Hierarchy check control messages (no posting).
	control.newgroup	Newsgroup creation control messages (no posting).
	control.rmgroup	Newsgroup removal control messages (no posting).
	junk			Unfiled articles (no posting).
	sklaff.swe.bbs		Allmäna diskussioner på svenska om bbser
	sklaff.swe.amiga	Allmäna diskussioner på svenska om allas vår fanastiska Amiga

Next up we need to give all user on localhost (for example, Sklaffkom users) write access. As a start, it's best to be restrictive here, so we'll only allow posts in our new groups. 

Edit readers.conf accordingly :

su news -c "nano /usr/local/news/etc/readers.conf" :

	auth "localhost" {
    hosts: "localhost, 127.0.0.1, ::1, stdin"
    default: "<localhost>"
	}

	access "localhost" {
    users: "<localhost>"
    newsgroups: "sklaff.swe.*"
    access: RPA
    addcanlockuser: none
	}

Important settings in inn.conf : 
su news -c "nano /usr/local/news/etc/inn.conf"

	pathhost:                    news.sklaff.dev
	pathnews:                    /usr/local/news
	- - -
	runasuser:                   news
	runasgroup:                  news
	domain:                      sklaff.dev
	server:                      sklaff.dev


Crucial settings in sklaff.h :

	/* Allow news postings in news-conferences */
	#define POSTING_OK 
	/* Machine name for news postings */
	#define MACHINE_NAME    "sklaff.dev"

	#define NEWSPRGM        "/usr/bin/inews -h" /*-h needed!  */

I think we should restart the server now :

	su news -c "/usr/local/news/bin/ctlinnd xexec innd"
	
TO BE CONTINUED