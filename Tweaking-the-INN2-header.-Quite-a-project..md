Need to save this information for future me and maybe someone else. This took me hours to figure out.

I thought I had everything configure nice and tidy in INN2, so I made a test post in SklaffKOM and then inspected it in my news spool folder.

I was not impressed :




    news@twilightnode:~/spool/articles/alt/test$ cat 1566
    Path: news.twilightnode.org!.POSTED.mail.twilightnode.org!not-for-mail
    From: totte@twilightnode.org (Totte Eriksson)
    Newsgroups: alt.test
    Subject: Another test
    Date: Mon, 18 May 2026 22:49:30 +0200 (CEST)
    Organization: The Twilight Node
    Sender: news%mail.twilightnode.org
    Message-ID: <10ufu0q$27hr$1@mail.twilightnode.org>
    MIME-Version: 1.0
    Content-Type: text/plain; charset=UTF-8
    Injection-Info: mail.twilightnode.org; posting-host="mail.twilightnode.org:172.234.115.63";
	logging-data="73276"; mail-complaints-to="usenet@mail.twilightnode.org"
    Xref: news.twilightnode.org alt.test:1566

A couple of issues :

* Path and Injection-Info: mail.twilightnode.org, I don't want that
* Sender line is crazy
* Posting-host "mail.twilightnode.org" is correct though, but it's not pretty, I want that to be just twilightnode.org

The fixes was mainly in the INN2-settings. Sklaffkom although, could have printed the defined MACHINE_NAME but it didn't (that's a bug and should be fixed by the time I'm posting this)

What I did :

Turns out Sender is not necessary. We can tell inews to not write it by giving the -P flag.

I recommend this setting in sklaff.h :

    #define NEWSPRGM "/usr/local/bin/inews -h -S -P"
    

-h = Always needed unless you have weird requirements  

-S = Do not add any additional signature (other than sklaffrc from Sklaffkom  

-P = Skip Sender:

Next, we have to edit inn.conf :

Add these if they're not there already :

    pathhost: news.twilightnode.org
    fromhost: twilightnode.org
    complaints: abuse@twilightnode.org
    organization: The Twilight Node

Don't forget to alias abuse to your user that actually checks mail.

Next we have readers.conf, you want to add some stuff to your localhost acces block like this :

I /usr/local/news/etc/readers.conf, i access "localhost":

    access "localhost" { 
    users: "<localhost>"
    newsgroups: "*"
    access: RPA
    addcanlockuser: none
    domain: twilightnode.org
    addinjectionpostinghost: false
}

Restart with :

    inncheck
    ctlinnd xexec innd
    
    

Next, I changed my hostname (should not be necessary in future Sklaffkom versions but here we go for now) :

    sudo hostnamectl set-hostname twilightnode.org

/etc/hosts :

    127.0.0.1       localhost
    my-public-ip    twilightnode.org mail.twilightnode.org mail
    

I restarted the relevant services and voila :

    Path: news.twilightnode.org!.POSTED!not-for-mail
    From: sklaff@twilightnode.org (Sklaffadmin)
    Newsgroups: alt.test
    Subject: Posting from BBS again
    Date: Mon, 18 May 2026 23:52:22 +0200 (CEST)
    Organization: The Twilight Node
    Message-ID: <10ug1mm$2btf$1@twilightnode.org>
    MIME-Version: 1.0
    Content-Type: text/plain; charset=UTF-8
    Injection-Info: twilightnode.org;
	logging-data="77744"; mail-complaints-to="abuse@twilightnode.org"
    Xref: news.twilightnode.org alt.test:1594

Perfect! Ready to post to Usenet :).