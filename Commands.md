# Commands

Key:  
`<Required>`  
`[Optional]`  

## Mute Points

**Alias':** `/mutepoints, /mp`  
_Base Permission:_ `dtpunishment.mutepoints`

 - `/mp show <player>` - Show how many Mute Points the specified player has.  
_Permission:_ `dtpunishment.mutepoints.show`

 - `/mp add <player> <amount>` - Add a specified amount of Mute Points to the specified player.     
_Permission:_ `dtpunishment.mutepoints.add`
  
 - `/mp remove <player> <amount>` - Remove a specified amount of Mute Points to the specified player.  
_Permission:_ `dtpunishment.mutepoints.remove`

## Ban Points  
  
**Alias':** `/banpoints, /bp`  
_Base Permission:_ `dtpunishment.banpoints`    
 
`/bp show <player>` - Show how many Ban Points the specified player has.    
_Permission:_ `dtpunishment.banpoints.show`
  
`/bp add <player> <amount>` - Add a specified amount of Ban Points to the specified player.     
_Permission:_ `dtpunishment.banpoints.add`  
   
`/bp remove <player> <amount>` - Remove a specified amount of Ban Points to the specified player.    
_Permission:_ `dtpunishment.banpoints.remove`

## Other Commands  

_Base Permission:_ `dtpunishment.dtp`  

`/dtp playerinfo [player]` - Show both Mute and Ban Point totals for yourself or a specified player.     
_Permission:_ `dtpunishment.playerinfo`  

## Admin Commands  
  
_Base Permission:_ `dtpunishment.dtp` 
 
`/dtp reloadconfig` - Reload the configs.  
_Permission:_ `dtpunishment.admin.reload`
  
`/dtp addwords <word>[,word,word,word...]` - Add word(s) to the banned word list.  
_Permission:_ `dtpunishment.admin.addwords`

`/dtp removewords <word>[,word,word,word...]` - Remove word(s) to the banned word list.   
_Permission:_ `dtpunishment.admin.removewords`

`/dtp listwords` - List all words on the banned word list.    
_Permission:_ `dtpunishment.admin.listwords`

`/dtp unmute <player>` - Unmute a specified player.    
_Permission:_ `dtpunishment.admin.unmute`

`/dtp lastoffence <player>` - Show the last offence.   
_Permission:_ `dtpunishment.admin.lastoffence`