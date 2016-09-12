# TOKEN 

Write to the @botfather on telegram, create a new bot and COPY THE TOKEN in the place of **TOKEN**


#  SCANNER_NAME 
there are 4 options:
* pogom
* pokemongo-map if you are using the standard version
* pokemongo-map-iv for the MangoScango fork, that allows you to have Iv and moves in the notification


# DB_TYPE 
there are two options:
* mysql 
* sqlite (most common one)


# DB_CONNECT:

* in case of SQLite you should place the pogom folder parh, it should be something like `/home/user/pogom` or `/home/user/PokemonGo-Map`
* in case of MYsql should have the following syntax: `"DB_CONNECT": "mysql://root:mysqlpassword@localhost:3306/databasename",`


# SEND_MAP_ONLY:

can be `true` or `false`, it determines if the bot send only the location or also a message with pokemon name for fast notification reading