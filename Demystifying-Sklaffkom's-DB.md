HEADER IN POSTS IN CONFERENCES :

Example post (new post) (In usenet group)

	10051:0:1754051663:0:0:0:38
	___________________________
	
	10051 : Text number
	0 : Author ID (if any - if zero mailadress / usenet "ID" used instead`
	1754051663 : Unix time
	0 : On a new post = always zero. On a comment of a post : has the text number of the post that was commented.
	0 : Unknown / always zero (?)
	0 : Unknown / always zero (?)
	38 : Number of lines

Example post (comment) (local conference)

	5:1000:1753236390:4:0:1000:2:0
	______________________________
	5 : Text number (th.num)
	1000 : Author ID (th.author)
	1753236390 : Unix time (th.time)
	4 : This text (5) is a comment of text (4). (th.comment_num)
	0 : Used with "personlig kommentar" to keep track of which conf original post is from? (th.comment_conf)
	1000 : "Receiver ID" (User ID of original poster) (th.comment_author)
	2 : Number of lines (th.size)
	0  : Text type? 0 = text, 1 = survey


And at the end :

	7:1002 (Comment in text 7 by user ID 1002) (?)