# Functionality

## Chat Filters

All filters, when triggered, block the message being sent and adds the corresponding amount of Mute Points as specified in the config.

### Spam Filters

**Caps Filter**

This filter will block messages with x% of caps in them.

**Message Spam Filter**

This filter will block messages when x amount of messages are sent in x amount of time.

**Character Spam Filter**

This filter will block messages which has x amount of repeated Characters.

### Banned words

This filter will block messages which include banned words from a list. You can specify banned words by adding them in the config or via commands.

## Automatic Punishments

As player accumulate Mute Points (either from the filters or via command), they will be automaticly muted for a certain amount of time per amount of Mute Points they have, after some time, ban points are added instead. As the player accumulates Ban Points (via automatic punishments or via command), they will be automaticly banned for a certain amount of time per amount of Ban Points they have. All values are changeable in the config.

