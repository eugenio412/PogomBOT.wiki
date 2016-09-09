In out new IVandMoves we added the IV support to scan. This is possible ONLY using a fork of PokemonGo-Map that you can find [here](https://github.com/MangoScango/PokemonGo-Map).

Be carefull It's not easy to set PokemonGo-Map as for pogom.

1. First download the right branch `git clone https://github.com/MangoScango/PokemonGo-Map.git -b IVs-and-Moves`
1. go to the config file folder: `cd PokemonGo-Map/config`
1. rename the file `mv config.ini.example config.ini`
1. edit it `nano config.ini`
1. add a starting point, the Gmaps key, some accounts and at the like #encounter write `encounter:     True`
1. disable the encounter for the most common weedle in order to mitigate ban chances
1. save with ctrl + O
1. go to the PogomBOT folder `mv ../../PogomBOT`
1. clone the Iv branch: `git clone https://github.com/eugenio412/PogomBOT.git -b IVandMoves`
1. edit the config file like the ordinary one
1. Run the bot! enjoy!