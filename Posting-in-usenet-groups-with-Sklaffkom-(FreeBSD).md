Prerequisites :

An INN news server that's relatively well configured (at least starts)
Sudo
A cli client such as tin/rtin (recommended - sudo pkg install tin)
Probably a domain or at the very least a subdomain
FreeBSD 14.x

By default, our news server is wide open when accessing from localhost, but closed to the public.

To enable public access we must configure an authentication mechanism - we will do this later in this post, but for now we only want Sklaffkom user to be able to post in our local groups.

