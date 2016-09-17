# TELEGRAM_TOKEN 

Write to the @botfather on telegram, create a new bot and COPY THE TOKEN in the place of **TOKEN**


#  SCANNER_NAME 
there are 4 options:
* pogom
* pokemongo-map if you are using the standard version
* pokemongo-map-iv for [Mangoscango Ivs-and-Moves branch](https://github.com/MangoScango/PokemonGo-Map/tree/IVs-and-Moves), that allows you to have Iv and moves in the notification


# DB_TYPE 
there are two options:
* mysql 
* sqlite (most common one)


# DB_CONNECT:

* in case of SQLite you should place the pogom folder parh, it should be something like `/home/user/pogom` or `/home/user/PokemonGo-Map`

* in case of MYsql should have the following syntax: `"DB_CONNECT": "mysql://root:mysqlpassword@localhost:3306/databasename",`

#DEFAULT_LANG

It can be
* en
* de
* fr
* zh_cn


# SEND_MAP_ONLY:

can be `true` or `false`, it determines if the bot sends only the location or also a message with pokemon name for fast notification reading

# POKEMON_MINIMUM_IV

**PokemonGO-Map develop branch ONLY**

It sets a minimum IV in order to stop low IV pokemons notifications, if you don't want a minimum IV set 0. It applies to every pokemon. If you are not using the **develop** branch of pokemonGo-map you should set it at 0 too.

# SEND_POKEMON_WITHOUT_IV

**PokemonGO-Map develop branch ONLY**

It is recommended to disable a lot of pokemons from the encounter blacklist in order to mitigate ban chanches, the blacklisted encounter pokemons are triggering a notification if this value is set to **true**