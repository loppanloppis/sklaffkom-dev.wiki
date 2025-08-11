Det är smart att tysta login helt för konto / account :

	sudo -u account touch /home/account/.hushlogin

	sudo -u account konto /home/konto/.hushlogin

For multilanguage make sure to chmod u+s also the English binaries :

	sudo cp sklaffkom_eng /usr/local/bin
	sudo chown sklaff /usr/local/bin/sklaffkom_eng 
	sudo chmod u+s /usr/local/bin/sklaffkom_eng

	sudo cp sklaffacct_eng /usr/local/bin 
	sudo chown sklaff /usr/local/bin/sklaffacct_eng 
	sudo chmod u+s /usr/local/bin/sklaffacct_eng






sudo nano /etc/passwd :


	account:x:1009:1009:Account manager,,,:/home/account:/usr/local/bin/sklaffacct_eng
	chad_smith:x:1010:1010:Chad Smith,,,:/home/chad_smith:/usr/local/bin/sklaffkom_eng



Sklaffadm purge i möten måste köras som root? Siffran uppdateras ej i "Lista möten" (men stämmer när man går in i mötet)