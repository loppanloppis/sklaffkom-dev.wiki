SklaffKOM v1.33beta4 supports Zork 1,2 and 3 as door games, here's how to set it up :

We use a modified fork of "Frotz" as the infocom interpreter :


    git clone https://github.com/loppanloppis/frotz-sklaffkom.git
    cd frotz-sklaffkom
    make
    sudo make install

_(We hope that it went well)_

We also need to set some defines in sklaff.h :

    #define DOORDIR         "/doors"                      <- I recommend a directory outside sklaffdir to avoid permissions problems
    #define FROTZ_BIN       "/usr/local/bin/frotz"        <- Path to the frotz binary
    #define FROTZ_ARGS      "-D 0 -Z 0 -R "               <- Disable colors on top, report 0 errors, saves in ./data dir
    #define FROTZ_HOME      DOORDIR "/frotz"              <- where infocom files and savedir lives (/doors/frotz is my suggestion) 
    #define FROTZ_ZORK1     "zork1.z3"                    <- Filename of zork1
    #define FROTZ_ZORK2     "zork2.z3"                    <- For simplicity you can downloads these files here :
    #define FROTZ_ZORK3     "zork3.z3"                    <- https://github.com/loppanloppis/sklaffkom-dev/tree/master/extprogs/infocom


Next we need to create directories

    sudo mkdir -p /doors/frotz/.data
    sudo chown sklaff:sklaff -R /doors
    sudo chmod 775 -R /doors (you may want to be more restrictive with permissions - up to you)


Download the .z3-infocom files and copy them over


    cp *.z3 /doors/frotz 

That should be it! Launch Sklaffkom and play with commands "Zork 1", "Zork 2" or "Zork 3"!