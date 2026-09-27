## forwardtoyell cheat sheet

Den gamla SMS-funktionen forwardtoyell i SklaffKOM fungerar fortfarande. Verifierat 2026 med Huawei E3276 + Telia 2G + ModemManager.

Kedjan är följande :

```
SMS -> USB-modem -> mmcli -> smsimport -> /usr/local/sklaff/db/sms/incoming/ -> smsprocess -> forwardtoyell -> MSG_SMS -> SklaffKOM
```

Resultat :

```
(Se) tiden ->

SMS (4673123456): Hej från mobilen!

(Se) tiden ->
```
## Vi antar...
Som vanligt har vi ett gäng antaganden : 

* Din sklaffkom-administratör heter sklaff och har gärna sudo-möjligheter. sudo används inte i den dagliga driften, men installationen förutsätter sudo eller root.

* USB-modemet sitter i samma burk som SklaffKOM körs ifrån. Det går även att köra remote från annan maskin (själv gör jag faktiskt det), men detta täcks just nu inte av denna cheat sheet. Jag behövde själv en sådan lösning eftersom min SklaffKOM för tillfället körs på en VPS någonstans ute i världen.

* Du jobbar med filerna i det allra senaste repot (commits **a37051a** och **2ec84bd** från 2026-09-27 är särskilt viktiga).

* SklaffKOM ligger i sina standard-kataloger (/usr/local/sklaff och /usr/local/bin).

**Så, låt oss börja!**

## forwardtoyell

Byggs separat :
```
make forwardtoyell
```

Installera exempelvis såhär :

```
sudo cp forwardtoyell /usr/local/bin/
```

Inputformatet är såhär :

```
SMS received
Timestamp: 2026-09-03T22:29:40+02
Sender: +4673123456

Hej från mobilen
!s
4673123456
```

forwardtoyell letar telefonnummer, stoppar vid !s och skickar innehållet som MSG_SMS.

Vi kan göra ett manuellt test av forwardtoyell innan vi går vidare. Se till att du är inloggad i SklaffKOM samtidigt :

```
printf 'SMS test\n\nTestar nya modemet :)\n!s\n4673123456\n' >/tmp/sms-test
forwardtoyell /tmp/sms-test
```

Detta bör visa :  
```
SMS (4673123456): Testar nya modemet :)

(Gå till) nästa möte -> 
```

Vi antar att det gick bra. Då ska vi få detta att fungera på riktigt.

## mmcli och modemet

Plugga in USB-modemet med simkortet i.

Verifiera med :

```
lsusb
mmcli -L
mmcli -m 0
```
Du kan behöva ersätta "-m 0" med just ditt modemnummer, både ovan och hädanefter. Modemnumret är dessutom **inte stabilt** och kan ändras vid till exempel omstart eller återanslutning av modemet. Därför använder vi senare modemets IMEI som permanent identifierare.

Observera att Modem-, SIM- och SMS-numren är separata index. SIM-numret ser du i outputen från "mmcli -m N", och SMS-numret får du när du listar
meddelanden.

Om outputen ser vettig ut är vi redo att gå vidare.

Ditt sim-kort är troligtvis låst och behöver låsas upp med pinkoden.

I modeminformationen ser du även vilket SIM-objekt som används, exempelvis:
```
primary sim path: /org/freedesktop/ModemManager1/SIM/0
```

Lås isåfall upp det med (_byt ut 1234 mot din riktiga pin-kod, naturligtvis_) :

```
sudo mmcli -i 0 --pin=1234  
```

Om modemet fortfarande är disabled (troligt) måste vi även köra :

```
sudo mmcli -m 0 --enable
```
För våra syften kan det även vara bra att tvinga 2G :

```
sudo mmcli -m 0 --set-allowed-modes=2g
```

Då kollar vi hur allt blev med "mmcli -m 0". Vettiga värden är typ :

```
state: registered
access tech: edge
current: allowed: 2g; preferred: none  
registration: home  
 ```
Nuså, nu kan du prova att skicka ett SMS till ditt nya nummer i modemet. Efter en stund, kolla om det kom fram med :  
  
```
mmcli -m 0 --messaging-list-sms
```
Du bör se ett SMS i den listan nu. Troligtvis nummer 0. Läs det :  
  
```
mmcli -s 0
```
Om det ser bra ut går vi vidare.

## PolicyKit-eländet

Jag fick problem med rättigheterna när hela kalaset kördes i cron. Det gick bra att läsa SMS, men inte att radera efteråt. Såhär såg det ut hos mig:

```
PolicyKit authorization failed:
not authorized for 'org.freedesktop.ModemManager1.Messaging'
```
Löstes med :

```
sudo nano /etc/polkit-1/rules.d/50-sklaff-sms.rules
polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.ModemManager1.Messaging" &&
        subject.user == "sklaff") {
        return polkit.Result.YES;
    }
});
```
Detta fungerar i Debian 12 och bör fungera lika bra i moderna RHEL/Rocky-system.

## SklaffKOM's nya SMS-spool

Vi behöver skapa ett gäng mappar :
```
sudo mkdir -p /usr/local/sklaff/db/sms/{incoming,processed,failed}
sudo chown -R sklaff:sklaff /usr/local/sklaff/db/sms
sudo chmod 750 /usr/local/sklaff/db/sms/{incoming,processed,failed}
```

## smsimport + konfiguration

Kör sedan "mmcli -m 0" igen och notera imei-numret.

I sklaffkom-repot finns en exempelconfig i etc/smsimport.conf. Kopiera den filen till /usr/local/sklaff/etc/. Editera den och klistra in ditt imei-nummer på rad 7.

```
IMEI="863781014456421"
```
I samma katalog hittar du scriptet "smsimport", lägg den bland övriga sklaffkom-executables, vanligtvis i /usr/local/bin.
```
sudo cp smsimport /usr/local/bin/
```
Kolla nu att det finns ett sms som ligger och lurar i modemet (annars får du nog skicka ett nytt) :

```
mmcli -m 0 --messaging-list-sms
```

Om det ser ut att finnas ett sms där så kan vi testa "smsimport" med argumentet -v för verbose. Lyckas det ska det se ut ungefär såhär :  
  
```
sklaff@t450s:~$ smsimport -v
smsimport: using modem /org/freedesktop/ModemManager1/Modem/0
smsimport: preparing local spool /usr/local/sklaff/db/sms
smsimport: storing 20260926T233200-2542022341.sms locally
successfully deleted SMS from modem
smsimport: deleted /org/freedesktop/ModemManager1/SMS/1 from modem
```
Som synes ovan har en ny fil skapats i sms-spoolen, i mitt fall med filnamnet "20260926T233200-2542022341.sms". Vi kan ju dubbelkolla :

```
sklaff@t450s:~$ ls -lah /usr/local/sklaff/db/sms/incoming/
total 16K
drwxr-x--- 2 sklaff sklaff 4.0K Sep 27 00:01 .
drwxr-x--- 5 sklaff sklaff 4.0K Sep  3 22:16 ..
-rw-r----- 1 sklaff sklaff   95 Sep 27 00:01 20260926T233200-2542022341.sms
```
Snyggt jobbat av oss!

## smsprocess

Då var det dags för den sista pusselbiten.

I repots /etc-katalog finns även det lilla scriptet smsprocess, som bland annat anropar just **forwardtoyell**. Installera den på vanligt sätt, förslagsvis :

```
sudo cp smsprocess /usr/local/bin
```
Starta nu SklaffKOM, och kör smsprocess i ett annat terminalfönster. Förhoppningsvis får vi BINGO!, och SMS'et syns inne i SklaffKOM. 

## Automatisering av ovanstående

Eftersom vi vill att SMS ska dyka upp fortast möjligt kör vi en intensiv cron på den, för användaren sklaff :

```
PATH=/usr/local/bin:/usr/bin:/bin
* * * * * /usr/local/bin/smsimport
* * * * * /usr/local/bin/smsprocess
```

**... och det var allt för den här gången.**