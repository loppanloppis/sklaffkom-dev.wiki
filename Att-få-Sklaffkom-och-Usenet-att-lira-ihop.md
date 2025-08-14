Först och främst behöver du installera en news-server. Själv har jag valt inn, och för enkelhetens skull väljer vi i denna guide att nöja oss med den version våran pakethanterare tillhandahåller :

Debian :  

	sudo apt install inn2

FreeBSD (som root) :  

	pkg install inn-2.7.3

Var programmet hamnar skiljer sig tyvärr drastiskt mellan de två. FreeBSD håller sig, som väntat, "True to the original" medans Debian har hittat på helt nya sökvägar. Det här slipper du om du bygger själv, men personligen fick jag något strul med Perl jag inte orkade gräva vidare i, så vi får ta det för vad det är.

TIPS!

I debian kan vi skapa symlinks så vi får vettiga sökvägar.

som root :

    mkdir /usr/local/news
    ln -s /etc/news /usr/local/news/etc
    ln -s /var/lib/news /usr/local/news/db
    ln -s /usr/lib/news/examples/ /usr/local/news/examples
    ln -s /usr/lib/news/* /usr/local/news/

Då funkar båda sökvägarna nedan i båda systemen. Behövs kanske provköras en gång till.

Först behöver vi troligtvis ändra några småsaker i sklaff.h : 

Debian :
  
  	#define NEWS_SPOOL      "/var/spool/news/articles"
	#define NEWS_GROUPS     "/var/lib/news/active"
	#define NEWSPRGM        "/usr/bin/inews"

FreeBSD :  

	#define NEWS_SPOOL      "/var/spool/news/articles"
	#define NEWS_GROUPS     "/usr/local/news/db/active"
	#define NEWSPRGM        "/usr/bin/inews"

Sedan tar vi en titt på konfigurationen för inn.

Debian :  
  
  	sudo nano /etc/news/inn.conf
  
FreeBSD (som root) :

	nano /usr/local/news/etc/inn.conf

Till att börja med kollar vi dessa :    
  
	organization: "Sklaff.dev" //Eller namnet på din BBS
	pathhost: news.sklaff.dev //Vanligtvis en subdomän
	ovmethod: tradindexed  //Låt denna default stå kvar  
	domain: sklaff.dev // Ditt domännamn (FQDN)
	artcutoff: 1825*

*"artcutoff" anger hur många dagar gammal en artikel får vara för att inn ska vilja importera den. Nu när vi testkör sätter vi den på 5 år för just nu vill vi bara ha in massa data och se hur sklaffkom hanterar den.

För stunden behöver vi inte bry oss om några andra inställningar.

Viktigt att känna till är att inn förväntar sig att det är användaren "news" som kör de flesta kommandon som hör til. Lite som att sklaffkom förväntar sig användaren "sklaff" ;).

Användaren "news" bör du redan ha i ditt system, den är dock inställd på att inte kunna logga in och av säkeretsskäl rekommenderas man att behålla det så.

Vi kör en liten check innan vi går vidare :  
  
Debian :  
  
  sudo -u news /usr/lib/news/bin/./inncheck -av -pedantic

FreeBSD :

  sudo -u news /usr/local/news/bin/./inncheck -av -pedantic

Vi förutsätter att programmet kördes utan klagomål ;).  
  
Nu kör vi igång servern.
  
Debian ;  
har kanske redan startat den åt dig, kontrollera det genom att :  
  
	sudo systemctl status inn2.service 	

Om den inte är igång, kör :  
  
  	sudo systemctl start inn2.service
  	
... och hoppas på det bästa.

I FreeBSD (som root) :

	su news -c /usr/local/news/bin/rc.news	

innd startar i bakgrunden och ger som default inten som helst ouput, så sålänge den inte klagar får vi anta att det gick bra.
 
Snabbt test för att kolla om servern är igång :

	telnet localhost 119

(Skall funka på båda plattformarna, om inte localhost funkar kan du prova med ditt hostname, din ip-adress eller 127.0.0.1 istället)  
  
Förhopningsvis får du nu svar ifrån servern, och kan ge kommandot "quit" för att avsluta.

Nu är det dags att välja ut ett gäng newsgrupper du vill synka med sklaffkom. För denna guides syfte väljer vi ut "comp.bbs.misc". Om du behöver ta dig ut på usenet för att kolla rekommenderar jag följande två gratis-alternativ :  
  
	https://www.eternal-september.org/
	https://news.blueworldhosting.com/

På eternal-september behöver man regga ett (gratis) konto, medans blueworldhosting.com är helt öppet för läsning (men konto krävs för att kunna posta egna inlägg). Bra klienter tycker jag är tin/rtin (cli) eller Sylpheed (gui).

Inn behöver känna till de grupper vi valt ut, det gör vi på följande sätt :  

Debian    

	sudo -u news /usr/lib/news/bin/./ctlinnd newgroup comp.bbs.misc

FreeBSD

	su news -c "/usr/local/news/bin/./ctlinnd newgroup comp.bbs.misc"
	
Förutsatt att servern startats korrekt ska du få ett "OK" från programmet.

Vi kommer ta en liten genväg nu, annars hade den här guiden blivit onödigt lång samt repeterat sådant som andra redan har skrivit. Istället för att konfigurera en fullt fungerande news-server med allt vad det innebär, dit andra kan ansluta kommer vi bara att tanka hem de artiklar vi vill ha. Ett utmärkt verktyg ingår redan i inn, vi behöver bara konfigurera den.

För att slippa strul med filrättigheter kan vi köra programmet som våran vanliga användare, förutsatt att vi lagt configfilen "pullnews.marks" i roten i våran hemkatalog.

Debian / FreeBSD
nano ~/pullnews.marks

Du kan klistra in följande som exempel. Vi väljer blueworldhosting just nu eftersom dom är helt öppna för läsning.

	#Format: (date is epoch seconds)
	#hostname[:port][_tlsmode] [username password]
	#     group date high
	news.blueworldhosting.com
        comp.bbs.misc
               
Observera att du måste ha exakt 4 mellanslag innan gruppnamnet, annars får du felmeddelande.
 
 Så startar vi pullnews :  
 
 Debin
  
  	 /usr/lib/news/bin/./pullnews -k50
   
FreeBSD  
	  
	  /usr/local/news/bin/./pullnews -k50
 
 -k50 anger vi för att vi vill att pullnews ska spara config-filen efter var 50'e artikel har lästs in. Pullnews kommer själv skriva i denna fil och ange datum senaste kollen efter nya inlägg gjorders, samt hur många artiklar som redan lästs in. Utan parametern -k50 skriver pullnews i filen efter att sessionen avslutats, och av erfarenhet vet jag att om nåt börjar strula kan pullnews råka radera hela config-filen och då får man börja om ifrån början - jobbigt med grupper som har tusentals artiklar ;).

Om vi gjort allt rätt ska programmet nu ladda hem samtliga artiklar i den aktuella gruppen, och förutsatt att artiklarna inte är äldre än den "cutoff" vi ställt in i inn.conf så kommer inn även lägga in artiklarna i sin databas.  
    
Pullnews ger rätt mycket info som det är, men vill man debugga kan man även ange flaggan -d5, för debug på level 5, förslagsvis.

Nu ska det finnas ett gäng artiklar i din "NEWS_SPOOL", vanligtvis /var/spool/news/articles.

Då ska vi äntligen skapa motsvarande möte inne i sklaffkom.

**Mötets namn måste vara identiskt med newsgruppen i fråga.**

	(Se) tiden - skapa m|te comp.bbs.misc
	  
	Typ av möte, (ö)ppet, (s)lutet, (h)emligt, (n)ews: news 
	  
	Mötet comp.bbs.misc skapat.
	  
	Du är nu medlem i comp.bbs.misc.
	 

Var också noga med att ange att det är ett "news"-möte :).

Så går vi ur sklaffkom och kör newstoss som användaren sklaff :

	newstoss comp.bbs.misc
	
 
Jag har personligen gjort newstoss väldigt "verbose", så om den inte hittar allt den behöver kommer den att tala om det ;). Men förhoppningsvis går allting bra och artiklarna ligger nu inne i sklaffkom i aktuellt möte. Ett tips är att slå av flaggan "Header" innan du börjar botanisera bland alla artiklar som finns på Usenet.

Observera att eftersom vi (ännu) inte satt upp en fullt fungerande usenet-server så laddas inga artiklar hem automatiskt, utan du behöver regelbundet köra "pullnews" och sedan "newstoss", och det går ju utmärkt att göra via cron.

Sklaffkom nöjer sig så långt, men varför inte ta det hela ett steg till och göra en äkta usenet-server. Härifrån skriver jag samtidigt som jag experimenterar, så förvänta er inte för mycket bara :D.

. . .

Bästa

Peter