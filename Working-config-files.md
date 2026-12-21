Working as of 2026-11-21 (SklaffKOM 1.34-dev)
## binkd.conf

```
#
# binkd.conf for Twilight Node
#

# CrashMail uses 5D BSO domain paths.
# fsxNet is the main domain. nixnet uses nixnet.056 and tqwNet uses
# tqwnet.539 (zone numbers are hexadecimal suffixes).
domain fsxnet /usr/local/ftn/outbound 21
domain nixnet /usr/local/ftn/nixnet 86
domain tqwnet /usr/local/ftn/tqwnet 1337
domain fidonet /usr/local/ftn/fidonet 2

address 21:3/242@fsxnet 86:546/20@nixnet 1337:1/130@tqwnet 2:221/250@fidonet

sysname "Twilight Node"
location "Sweden"
sysop "Peter London"
nodeinfo 115200,TCP,BINKP

log /usr/local/ftn/log/binkd.log
loglevel 5
conlog 4

inbound /usr/local/ftn/inbound
inbound-nonsecure /usr/local/ftn/insecure
temp-inbound /usr/local/ftn/temp

minfree 2048
minfree-nonsecure 2048

try 1
hold 1h

rescan-delay 10m

send-if-pwd
exec "/usr/local/bin/after-binkd" *
prescan

#
# Uplinks
# Format:
# node ADDRESS@domain HOST[:PORT] SESSION_PASSWORD
#
node 21:3/100@fsxnet -4 n3.z21.bbs.dege.au PASSWORD
node 86:50/1@nixnet fido.unen.net:24554 PASSWORD
node 1337:1/100@tqwnet -md hub.uk.erb.pw PASSWORD
node 2:221/1@fidonet f1.n221.z2.fidonet.fi:24554 PASSWORD
```

## crashmail.prefs
_To avoid endless scrolling, I limited the number of areas to 3 per network, in reality I have way more..._

```
; crashmail.prefs

SYSOP "Peter London"

LOGFILE "/usr/local/ftn/log/crashmail.log"
LOGLEVEL 2

DUPEFILE "/usr/local/ftn/log/crashmail.dupes" 20000
DUPEMODE BAD
LOOPMODE LOG+BAD

MAXPKTSIZE 50
MAXBUNDLESIZE 100

; Keep zone 21 as the BSO base zone.
DEFAULTZONE 21

INBOUND "/usr/local/ftn/inbound"
OUTBOUND "/usr/local/ftn/outbound"
TEMPDIR "/usr/local/ftn/temp"
CREATEPKTDIR "/usr/local/ftn/temp"
PACKETDIR "/usr/local/ftn/outbound"
STATSFILE "/usr/local/ftn/log/crashmail.stats"

PACKER "ZIP" "/usr/bin/zip -j %a %f" "/usr/bin/unzip -j %a" "PK"

; Local FTN addresses. DOMAIN belongs to the AKA immediately above it.
AKA 21:3/242.0
DOMAIN "fsxnet"
AKA 86:546/20.0
DOMAIN "nixnet"
AKA 1337:1/130.0
DOMAIN "tqwnet"
;AKA 2:20/9999.0
;DOMAIN "fidonet"
AKA 2:221/250.0
DOMAIN "fidonet"


; Fidonet uplink
ROUTE "2:221/1.0" "2:221/1.0" 2:221/250.0
ROUTE "2:*/*.*" "2:221/1.0" 2:221/250.0

ROUTE "21:3/*.*" "21:3/100.0" 21:3/242.0
ROUTE "21:*/*.*" "21:3/100.0" 21:3/242.0
ROUTE "86:546/*.*" "86:50/1.0" 86:546/20.0
ROUTE "86:*/*.*" "86:50/1.0" 86:546/20.0
ROUTE "1337:1/*.*" "1337:1/100.0" 1337:1/130.0
ROUTE "1337:*/*.*" "1337:1/100.0" 1337:1/130.0

; Tommi Fidonet uplink
NODE 2:221/1.0 "ZIP" "PASSWORD" PACKNETMAIL AUTOADD
DEFAULTGROUP D
REMOTEAF "AreaFix" "PASSWORD"
REMOTESYSOP "Tommi Koivula"


; fsxNet uplink
NODE 21:3/100.0 "ZIP" "PASSWORD" PACKNETMAIL AUTOADD
DEFAULTGROUP A
REMOTEAF "AreaFix" "PASSWORD"
REMOTESYSOP "Deon George"

; nixnet uplink
NODE 86:50/1.0 "ZIP" "PASSWORD" PACKNETMAIL AUTOADD
DEFAULTGROUP B
REMOTEAF "AreaFix" "PASSWORD"

; tqwNet uplink
NODE 1337:1/100.0 "ZIP" "PASSWORD" PACKNETMAIL AUTOADD CRASH
DEFAULTGROUP C
REMOTEAF "AreaFix" "PASSWORD"
REMOTESYSOP "MeaTLoTioN"

; Netmail messagebases
NETMAIL "NETMAIL" 21:3/242.0 MSG "/usr/local/ftn/netmail" FORWARD
NETMAIL "NIX_NETMAIL" 86:546/20.0 MSG "/usr/local/ftn/netmail/NIXNET" FORWARD
NETMAIL "TQW_NETMAIL" 1337:1/130.0 MSG "/usr/local/ftn/netmail/TQWNET" FORWARD
;NETMAIL "FIDO_NETMAIL" 2:20/9999.0 MSG "/usr/local/ftn/netmail/FIDONET" FORWARD
NETMAIL "FIDO250_NETMAIL" 2:221/250.0 MSG "/usr/local/ftn/netmail/FIDONET250" FORWARD

; Shared bad-message area
AREA "BAD" 21:3/242.0 MSG "/usr/local/ftn/echomail/BAD"

AREA "FSX_DAT" 21:3/242.0 MSG "/usr/local/ftn/echomail/FSX_DAT"
EXPORT %21:3/100.0
GROUP A
DESCRIPTION "fsxNet data"

AREA "FSX_GEN" 21:3/242.0 MSG "/usr/local/ftn/echomail/FSX_GEN"
EXPORT %21:3/100.0
GROUP A
DESCRIPTION "fsxNet general"

AREA "FSX_BBS" 21:3/242.0 MSG "/usr/local/ftn/echomail/FSX_BBS"
EXPORT %21:3/100.0
GROUP A
DESCRIPTION "fsxNet BBS discussion"

; nixnet administration/test area
AREA "NIX_ADMIN" 86:546/20.0 MSG "/usr/local/ftn/echomail/NIX_ADMIN"
EXPORT %86:50/1.0
GROUP B
DESCRIPTION "nixnet administration and testing"

AREA "NIX_AUTO" 86:546/20.0 MSG "/usr/local/ftn/echomail/NIX_AUTO"            
EXPORT %86:50/1.0                                                               
GROUP B                                                                         
DESCRIPTION "nixnet auto"                                 
                                                                                
AREA "NIX_LINUX" 86:546/20.0 MSG "/usr/local/ftn/echomail/NIX_LINUX"            
EXPORT %86:50/1.0                                                               
GROUP B                                                                         
DESCRIPTION "nixnet linux"                                 
                                                                                
; tqwNet echo areas
AREA "TQW_ADS" 1337:1/130.0 MSG "/usr/local/ftn/echomail/TQW_ADS"
EXPORT %1337:1/100.0
GROUP C
DESCRIPTION "BBS Adverts"

AREA "TQW_BBSGEN" 1337:1/130.0 MSG "/usr/local/ftn/echomail/TQW_BBSGEN"
EXPORT %1337:1/100.0
GROUP C
DESCRIPTION "General BBS Chat"

AREA "TQW_BOT" 1337:1/130.0 MSG "/usr/local/ftn/echomail/TQW_BOT"
EXPORT %1337:1/100.0
GROUP C
DESCRIPTION "roBOT output"

; Template for automatically added Fidonet echoes
AREA "DEFAULT_D" 2:221/250.0 MSG "/usr/local/ftn/echomail/FIDONET/%a"

AREA "question/answer_box" 2:221/250.0 MSG "/usr/local/ftn/echomail/FIDONET/question_answer_box"
EXPORT %2:221/1.0
GROUP D
DESCRIPTION "Fidonet question/answer_box"

AREA "1042.LINKS.PROBLEM" 2:221/250.0 MSG "/usr/local/ftn/echomail/FIDONET/1042_LINKS_PROBLEM"
EXPORT %2:221/1.0
GROUP D

AREA "10TH_AMD" 2:221/250.0 MSG "/usr/local/ftn/echomail/FIDONET/10TH_AMD"
EXPORT %2:221/1.0
GROUP D
```