1. from the pogom folder move to the upper one: `cd ../` 
1. if you type `ls` you should see the pogom folder with other folders, if you don't you weren't in the right starting folder
1. clone the new version `git clone https://github.com/eugenio412/PogomBOT.git`
1. enter the new bot folder `cd PogomBOT`
1. move the userdata `mv ../pogom/userdata/ userdata`
1. create the config file: `mv config-bot.json.example config-bot.json`
1. edit the config file: `nano config-bot.json` (or the text editor that you prefer)
1. put your bot token in TELEGRAM_TOKEN and your path in POGOM_PATH (should be `../pogom` if you followed this guide step by step)
1. save it with ctrl + o (or save with your text editor)
1. run the bot `python3.4 pogobot.py`
1. ENJOY