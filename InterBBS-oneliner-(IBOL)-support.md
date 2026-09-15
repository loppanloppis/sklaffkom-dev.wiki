SklaffKOM v1.33rc2 just got a new random feature - **InterBBS oneliner support**. :D

## Introduction 

Why, one may ask. 

For a long time I've wanted to have a small "wall" displayed during logout, showing the most recent oneliners submitted by other callers.

Realizing there probably wouldn't be much traffic on a wall limited to one SklaffKOM installation, my first idea was to write some kind of universal wall door that other BBSes could connect to — a bit like the uMRC chat.

As it turns out, someone else already invented this. :)

**IBOL (InterBBS Oneliner)** is available as a Mystic add-on by Darryl Perry, and its messages are currently distributed through the fsxNet `FSX_DAT` echomail area.

The nice thing is that there really isn't much magic involved. Each oneliner is stored as ordinary, unencrypted FTN echomail:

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

This made IBOL quite easy to integrate into SklaffKOM without introducing yet
another network protocol.

## SKlaffKOM ♥ IBOL

The SklaffKOM implementation consists of several parts :

* The InterBBS wall can automatically be displayed during normal logout.
* Users get an InterBBS user flag, allowing them to disable the logout wall
if they don't want to see it.
* The commands "Väggen" / "Wall" display the wall on demand.
* ibolimport imports IBOL messages from FSX_DAT into a small local cache used by SklaffKOM.
* ftntoss and ftnqueue-runner handle outgoing oneliners.

## IBOL is optional

By default, the automatic logout wall is disabled.

If you don't want IBOL on your BBS, you don't have to do anything. The rest of
SklaffKOM works exactly as before.

If you do want it, there's a little configuration to do first.

Keep reading. :D

## Installation and configuration

We assume you are already connected to fsxNet, subscribed to FSX_DAT, and your echobase is stored in .MSG format in a directory on your server (such as /ftn/echomail/FSX_DAT, for example). 

On a new installation, run ibolimport --rebuild once:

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

When enabled, the InterBBS user flag defaults to on, so users will see the wall
during normal logout unless they choose to disable it.

The default settings for outgoing oneliners should normally be left alone:

```
#define IBOL_ONELINER_MAX 65
#define IBOL_FTN_DOMAIN   "fsxnet"
#define IBOL_FTN_AREA     "FSX_DAT"
```
IBOL_ONELINER_MAX is the maximum length of a locally posted oneliner.

Outgoing messages are queued by SklaffKOM and exported by ftntoss /
ftnqueue-runner.

A separate FSX_DAT conference inside SklaffKOM is not required. The FTN
configuration is used directly when the message is exported.

## Using the wall

The wall can be displayed at any time with command "Väggen" in the Swedish version, or "Wall" in the English version.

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

After displaying the wall, SklaffKOM asks whether you want to add a new oneliner.

If you do, it is queued as an outgoing IBOL message and later exported to FSX_DAT by the normal FTN queue machinery.

## User preference

When the automatic logout wall is enabled by the SysOp, individual users can still choose whether they want to see it, by turning the new "InterBBS"-flag on or off.

Disabling the flag only disables the automatic wall during logout. The Väggen / Wall command can still be used manually.

## That's it

That's pretty much it. :)

Enjoy and please report any weaknesses or oversights (aka bugs) on my part 🤣

Peter