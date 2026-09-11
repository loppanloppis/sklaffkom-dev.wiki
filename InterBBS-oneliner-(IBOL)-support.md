SklaffKOM v1.33rc2 just got a new random feature - InterBBS oneliner support.
# Introduction 
Why, one may ask. Well, for a long time I've wanted to have a "wall" displayed during logout, displaying the most recent oneliners submitted by other callers. Realizing there won't be much traffic, I wanted to write a "universal" wall door for other bbs'es to connect to (like the uMRC chat), however it turned out someone else already invented this, it's available as a Mystic add-on ([IBOL by Darryl Perry](https://phoenix.bnbbbs.net/files/fsxnet/fsx_mutl/index.html)).

Currently, the traffic is in the fsxnet FSX_DAT echo area, and each "oneliner" is stored as unecrypted, regular echomail. Like so :

```
─ fsxNet data (21:3/242) ───────────────────────────────────────────── FSX_DAT ─
 Msg  : 6582 of 6586                        Snt
 From : Fissile Syntax                      21:1/227         15 Aug 26 19:04:04
 To   : IBBS1LINE                                            15 Aug 26 23:26:14
 Subj : InterBBS Oneliner
─326────────────────────────────────────────────────────────────────────────────
Author: Fissile Syntax
Source: Shibboleths
Oneliner: There are 17 days remaining until the catastrophic event.

--- Mystic BBS v1.12 A48 (Linux/64)
 * Origin: Shipwrecks & Shibboleths [San Francisco, CA - USA] (21:1/227)
```
The SklaffKOM implementation consists of several parts :

* Automatic display of the wall during logout.
* A new user flag for the users who really don't want to see this wall.
* A new command : "Väggen" / "Wall", that displays the same wall "on demand" so to speak.
* A new cron tool - ibolimport - responsible for the imports. (ftntoss has built in support for posting oneliners). 

**NOTE! By default, everything regarding this wall is disabled. SysOp's who don't want it really don't have to anything.**

To get it running, some configuration is needed. Keep reading :D.

# How to get this working

We assume you already subscribe to FSX_DAT and your echobase is /ftn/echomail/FSX_DAT. You're running SklaffKOM v1.33rc2 or later.

We first have to rebuild the cache (only once on each new installation) :

`./ibolimport --rebuild /ftn/echomail/FSX_DAT`

It will import all current oneliners to a format SklaffKOM will understand. A new folder is created automatically (SKLAFFDIR/db/ibol).

For future posts to arrive, put this in crontab :

`18 */6 * * * /usr/local/bin/ibolimport --update /ftn/echomail/FSX_DAT >/dev/null 2>&1`

It does not need to be run particilarly often since updates are sparse. Once a day or so.

Last thing we need to do is to enable it in sklaff.h. Change this value to anything above 0 :
```
#define IBOL_LOGOUT_COUNT 0
```

5 or so makes sense.

The default settings for exporting oneliners should probably be left untouched :

```
#define IBOL_ONELINER_MAX 65
#define IBOL_FTN_DOMAIN   "fsxnet"
#define IBOL_FTN_AREA     "FSX_DAT"
```
ftntoss and ftnqueue-runner are responsible for shipping your oneliners. A FSX_DAT conference in SklaffKOM is **not** required.

Quick demo :
```
(Gå till) nästa möte -> väggen

Senaste från InterBBS-väggen:

Fissile Syntax på Shibboleths, 2026-08-15 19:04:
> There are 17 days remaining until the catastrophic event.

timmymagic på ConstructiveChaosBBS, 2026-08-14 17:16:
> Hello Peter London! I'm also calling from London! Oi!

Peter London på Twilight Node, 2026-08-14 00:07:
> Hello World! First test from my BBS the Twilight Node. Cheers.

Vill du skriva en rad? (j/n) n

(Gå till) nästa möte -> 
```
Enjoy and please report any weaknesses or oversights (aka bugs) on my part 🤣

Peter