* Det är smart att tysta login helt för konto / account :

    sudo -u account touch /home/account/.hushlogin

    sudo -u account konto /home/konto/.hushlogin

**OBS! Varför visas ej "File shown when applying for account." i engelska sklaffkom?** - For multilanguage make sure to chmod u+s also the English binaries :

sudo cp sklaffkom_eng /usr/local/bin
sudo chown sklaff /usr/local/bin/sklaffkom_eng
sudo chmod u+s /usr/local/bin/sklaffkom_eng

sudo cp sklaffacct_eng /usr/local/bin
sudo chown sklaff /usr/local/bin/sklaffacct_eng
sudo chmod u+s /usr/local/bin/sklaffacct_eng




* Sklaffadm purge i möten måste köras som root? Siffran uppdateras ej i "Lista möten" (men stämmer när man går in i mötet)