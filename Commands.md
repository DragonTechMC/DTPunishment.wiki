# Commands

Key:  
`<Required>`  
`[Optional]`  

## Mute Points

**Alias':** `/mutepoints, /mp`  
_Base Permission:_ `dtpunishment.mutepoints`

**Show how many Mute Points the specified player has.**   
`/mp show <player>`  
_Permission:_ `dtpunishment.mutepoints.show`

**Add a specified amount of Mute Points to the specified player.**  
`/mp add <player> <amount>`    
_Permission:_ `dtpunishment.mutepoints.add`

**Remove a specified amount of Mute Points to the specified player.**  
`/mp remove <player> <amount>`  
_Permission:_ `dtpunishment.mutepoints.remove`

## Ban Points  
  
**Alias':** `/banpoints, /bp`  
_Base Permission:_ `dtpunishment.banpoints`    

**Show how many Ban Points the specified player has.**  
`/bp show <player>`   
_Permission:_ `dtpunishment.banpoints.show`

**Add a specified amount of Ban Points to the specified player.**   
`/bp add <player> <amount>`   
_Permission:_ `dtpunishment.banpoints.add`  

**Remove a specified amount of Ban Points to the specified player.**   
`/bp remove <player> <amount>`  
_Permission:_ `dtpunishment.banpoints.remove`

## Other Commands  

_Base Permission:_ `dtpunishment.dtp`  

**Show both Mute and Ban Point totals for yourself or a specified player.**  
`/dtp playerinfo [Optional]`    
_Permission:_ `dtpunishment.playerinfo`  

## Admin Commands  
  
_Base Permission:_ `dtpunishment.dtp` 

**Reload the configs.**  
`/dtp reloadconfig`  
_Permission:_ `dtpunishment.admin.reload`

**Add word(s) to the banned word list.**  
`/dtp addwords <word>[,word,word,word...]`  
_Permission:_ `dtpunishment.admin.addwords`

**Remove word(s) to the banned word list.**  
`/dtp removewords <word>[,word,word,word...]`  
_Permission:_ `dtpunishment.admin.removewords`

**List all words on the banned word list.**  
`/dtp listwords`    
_Permission:_ `dtpunishment.admin.listwords`

**Unmute a specified player.**
`/dtp unmute <player>`    
_Permission:_ `dtpunishment.admin.unmute`

**Show the last offence.**  
`/dtp lastoffence <player>`   
_Permission:_ `dtpunishment.admin.lastoffence`