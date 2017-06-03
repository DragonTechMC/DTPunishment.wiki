# Configuration 


## dtpunishment.conf

This configuration file contains Database options and punishment settings.

### Punishment settings

**Ban Points**

```
    banpoints=[
        {
            banpoints=0
            length="1d"
            threshold=10
        }
```

* `banpoints=0` is the amount of ban points added if the punishment is triggered (only used for the Mute Point section).
* `length="1d"` is the length of time the player will be banned for.
* `threshold=10` is the amount of Ban Points needed to trigger the Ban punishment.

**Mute Points**

```
     mutepoints=[
        {
            banpoints=0
            length="5m"
            threshold=5
        },
```

* `banpoints=0` is the amount of ban points added if the punishment is triggered.
* `length="5m"` is the length of time the player will be muted for.
* `threshold=5` is the amount of Mute Points needed to trigger the Mute punishment.

You can add as many or as little punishments as you wish.

## chat.conf

This section is for the Chat Filters

## Filter Settings

**Banned Words**

```
banned {
    mutepoints=4
    words=[
        "*Word1",
        "*Word2",
        "Word3",
        "Word4"
    ]
}
```

* `mutepoints=4` is the amount of Mute Points added if a player says one of the words in the list.
* `words=["Word1","*Word2"]` are the words which are banned. Adding a * before the word will make it so that it will still detect it if used in another word.

**Caps Spam Filter**

```
caps {
    "minimum_length"=4
    mutepoints=1
    percentage=60
}
```

* `"minimum_length"=4` is the minimum length of a message before it filters the message (So you'd be able to say 4 letters in caps if that is the entire message).
* `mutepoints=1` is the amount of Mute Points added if the player triggers the filter.
* `percentage=60` is the percentage of caps needed in a message before the filter is triggered.

**Character Spam Filter**

```
characterspam {
    mutepoints=1
    "repeated_characters"=10
}
```

* `mutepoints=1` is the amount of Mute Points added if the player triggers the filter.
* `"repeated_characters"=10` is how many characters need to repeated before the filter is triggered.

**Message Spam Filter**

```
spam {
    "max_messages"=3
    mutepoints=1
    seconds=10
}
```

* `"max_messages"=3` is the maximum amount of messages a player can spam before it triggers the filter.
* `mutepoints=1` is the amount of Mute Points added if the player triggers the filter.
* `seconds=10` is the amount of seconds the plugin will watch for repeated messages.
