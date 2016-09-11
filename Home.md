###Migration from previous versions
[[update guide|update guide]]


## Installation:
1. Clone the repository `https://github.com/eugenio412/PogomBOT.git`
1. Install the dependencies `sudo pip3 install -r requirements.txt -U`
1. ~~Move the bot file (pogobot.py and config-bot.json) to your pogom folder (MUST BE IN THE SAME FOLDER AS pogom.db)~~
1. Go to telegram and talk to the @BotFather
1. Copy `config-bot.json.example` to `config-bot.json` with 
`mv config-bot.json.example config-bot.json`
1. Create a new bot and COPY THE TOKEN INSIDE the file `config-bot.json` in the place of **TOKEN**
1. Set path to pogom inside `config-bot.json`. If the PogoBOT folder is next to pogom folder the path should be `/home/user/Documents/pogom`, IF YOU ARE USING pokemongo-Map you should write something like `/home/user/Documents/PokemonGo-Map` inside the brackets.
1. run `python3.4 pogobot.py`
1. Go to telegram and write /start to !!YOUR!! bot (not the same of the picture please)
1. to be notified of a certain pokemon write to it `/add 1` changing the pokemon number as you want
1. to be notified by pokemon RARITY write `/addbyrarity 5` changing the number from 5 (ultrarare) to 1 common
1. save your scanner pokemons before shutting down the bot with /save, than you can restore your notifications with /load at the next start up


If you want to dig deeper in the script go and first check the [telegram bot api](https://core.telegram.org/bots/api)
or check the examples made in the [python-telegram-bot repository](https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples) and their [wiki](https://github.com/python-telegram-bot/python-telegram-bot/wiki)

NOTE: if you stop the bot it will forget all the pokemon to scan, you should set it again

## Troubleshooting
Our troubleshooting guide is at [[Troubleshooting|Troubleshooting]]

# ISSUES AND PULL REQUESTS ARE WELCOME

## Commands
commands are at [[commands|commands]]