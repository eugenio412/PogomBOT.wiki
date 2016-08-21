## Installation:
1. Clone the repository `https://github.com/eugenio412/PogomBOT.git`
2. Install the dependencies `sudo pip3 install -r requirements.txt -U`
3. Move the bot file (pogobot.py and config-bot.json) to your pogom folder (MUST BE IN THE SAME FOLDER AS pogom.db)
4. Go to telegram and talk to the @BotFather
5. Create a new bot and COPY THE TOKEN INSIDE the file `config-bot.json` in the place of **TOKEN**
6. run `python3.4 pogobot.py`
7. Go to telegram and write /start to !!YOUR!! bot (not the same of the picture please)
8. to be notified of a certain pokemon write to it `/add 1` changing the pokemon number as you want
9. to be notified by pokemon RARITY write `/addbyrarity 5` changing the number from 5 (ultrarare) to 1 common

If you want to dig deeper in the script go and first check the [telegram bot api](https://core.telegram.org/bots/api)
or check the examples made in the [python-telegram-bot repository](https://github.com/python-telegram-bot/python-telegram-bot/tree/master/examples) and their [wiki](https://github.com/python-telegram-bot/python-telegram-bot/wiki)

NOTE: if you stop the bot it will foget all the pokemon to scan, you should set it again

## Troubleshooting
Our troubleshooting guide is at [[Troubleshooting|Troubleshooting]]

# ISSUES AND PULL REQUESTS ARE WELCOME

## Commands
commands are at [[commands|commands]]