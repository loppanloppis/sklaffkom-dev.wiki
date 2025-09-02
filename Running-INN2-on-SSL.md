Key points :

     innd does not, however, know how to listen for connections to that separate port (563).

* use certbot to get certificates for news.server.com

* become root and copy /etc/letsencrypt/live/news.server.com/*.pem /usr/local/news/etc
* sydo chown news:news /usr/local/news/etc/*.pem
* sudo chmod 600 /usr/local/news/*.pem

Install xinetd

sudo nano /etc/xinet.d/nntps

    service nntps
    {
    socket_type = stream
    protocol = tcp
    wait = no
    user = news
    server = /usr/local/news/bin/nnrpd
    server_args = -S
    disable = no
    }

sudo systemctl restart xinetd