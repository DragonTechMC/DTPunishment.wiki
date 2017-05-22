# Commands

Key:
`<Required>`  
`[Optional]`  

## Mute Points

Alias': `/mutepoints, /mp`  
Base Permission: `dtpunishment.mutepoints`

`/mp show <player>`  
Shows how many Mute Points the specified player has.  
Permission: `dtpunishment.mutepoints.show`

`/mp add <player> <amount>`  
Adds a specified amount of Mute Points to the specified player.  
Permission: `dtpunishment.mutepoints.add`

`/mp remove <player> <amount>`  
Removes a specified amount of Mute Points to the specified player.  
Permission: `dtpunishment.mutepoints.remove`

## Ban Points  
  
Alias': `/banpoints, /bp`  
Base Permission: `dtpunishment.banpoints`    

`/bp show <player>`  
Shows how many Ban Points the specified player has.  
Permission: `dtpunishment.banpoints.show`

`/bp add <player> <amount>`  
Adds a specified amount of Ban Points to the specified player.  
Permission: `dtpunishment.banpoints.add`

`/bp remove <player> <amount>`  
Removes a specified amount of Ban Points to the specified player.  
Permission: `dtpunishment.banpoints.remove`

## Other Commands  

Base Permission: `dtpunishment.dtp`  

`/dtp playerinfo [Optional]`  
Shows both Mute and Ban Point totals for yourself or a specified player.  
Permission: `dtpunishment.playerinfo`

## Admin Commands  
  
Base Permission: `dtpunishment.dtp` 

`/dtp reloadconfig`  
Reloads the configs.  
Permission: `dtpunishment.admin.reload`

`/dtp addwords <word>[,word,word,word...]`  
Add word(s) to the banned word list.  
Permission: `dtpunishment.admin.addwords`

`/dtp removewords <word>[,word,word,word...]`  
Remove word(s) to the banned word list.  
Permission: `dtpunishment.admin.removewords`

`/dtp listwords`  
Lists all words on the banned word list.  
Permission: `dtpunishment.admin.listwords`

`/dtp unmute <player>`  
Unmute a specified player.  
Permission: `dtpunishment.admin.unmute`

`/dtp lastoffence <player>`   
Shows the last offence.  
Permission: `dtpunishment.admin.lastoffence`