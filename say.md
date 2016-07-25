`say` is a command that says stuff in chat. By default it says things in GlobalChat, however it can be configured to say things in other chats with the argument -c. An exhaustive list of arguments and grammar is below.

# Grammar

`say {-isc} [message]`

Short arguments can be concatenated together in the same argument section. This makes `say -is` a valid command for saying things interactively while signing them with your name. If a short flag needs text after it, it can also be concatenated, like `say -scGlobalChat`, however the content flag must come last.

There can only ever be one long flag in a given argument, and if a long flag needs more text after it, it must be in a new argument.

# Arguments

## --channel, -c

Says things in the given channel.

`say --channel Memes here come dat boi` 

`say-cMemes here come dat boi`

## --sign, -s

Sign the message with your IGN.

`say --sign Test.`

 `say -s Test.`

## --interactive, -i

Use the command interactively, putting you in a mode where all text messaged to DevotedBot will be said in chat.

`say --interactive` 

`say -i`

## --name, -n

Fake signatures of people. If this flag is present, -s is assumed.

`say --name Bonkill I'll do it later.`

`say -nBonkill I actually spend the server money on alcohol mostly.`