*WORK IN PROGRESS*

We assume that :

You have created a bunch of newsgroups that you're able to post in locally, to my knowledge this is the default setting in INN2 but to be sure we can check the config :

sudo -u news nano /usr/local/news/etc/readers.conf OR su news -c "nano /usr/local/news/etc/readers.conf"

    auth "localhost" { 
        hosts: "localhost, 127.0.0.1, ::1, stdin" 
        default: "" 
    }
    
    access "localhost" { 
    users: "<localhost>" 
    newsgroups: * 
    access: RPA 
    addcanlockuser: none 
    }

Your news-server is reachable from outside our own network (generally we just need to open port 119 in our firewall:

telnet news.sklaff.dev 119

    Trying 172.234.120.199... Connected to news.sklaff.dev. Escape character is '^]'. 200 news.sklaff.dev InterNetNews NNRP server INN 2.7.2

The response code (200) doesn't matter for now, as long as we can establish a connection we should be fine

Time to create users and passwords. For password creation we'll use Perl. Users and passwords needs to be stored in a file that the "news"-user can read.

Go to any directory with generous access (such as /tmp).

We create a user called "testing" with password "testing" (don't forget to delete this user later haha).

To create the password, we type "testing" in cleartext and apparently a salt is needed to (salt01 in my example :

    perl -le 'print crypt("testing", q{$y$j9T$salt01$})'

This hashed string is the new password for the user "testing" :

    $y$j9T$sklaff1$yjhaHyK9gxvbPomACL1bRWvJ3mV6YFqiqaoMnrQH4E7

From now on the security is not top notch but we'll worry about that later.

Now we create a new file to store user credentials, we use the format username:password. (Note to self : don't forget increase the security later) :

sudo -u news nano /usr/local/news/db/users.pass OR su news -c "nano /usr/local/news/db/users.pass"

    testing:$y$j9T$sklaff1$yjhaHyK9gxvbPomACL1bRWvJ3mV6YFqiqaoMnrQH4E7

Save the file. Now we need to edit readers.conf.

sudo -u news nano /usr/local/news/etc/readers.conf OR su news -c "nano /usr/local/news/etc/readers.conf"

    auth all { 
    auth: "/usr/local/news/bin/auth/passwd/./ckpasswd -f /usr/local/news/db/users.pass" 
    auth: ckpasswd 
    } 
    access full { 
    users: * newsgroups: * 
    }
    
    
Let's first test if this works locally :

    (echo 'ClientAuthname: 'testing ; echo 'ClientPassword: testing') | /usr/local/news/bin/auth/passwd/./ckpasswd -f /usr/local/news/db/users.pass

If it returns "User:testing", we're all good, and as long as port 119 is open to the world, you can now create real users with the method above.

Don't forget to delete the test / testing-user :).