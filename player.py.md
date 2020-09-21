**Class Name:** `User`

**TIP:** It is better to use a UUID for the players name

**Functions:**
- `get_info`: 
        To get the info of a user. The user does not have to be on Hypixel for this to work. 
        They have to be at least logged in once to hypixel, however.
        https://docs.slothpixel.me/#operation/getPlayer

        **Items:**
        - :uuid:`string`
        - :username:`string`
        - :online:`boolean`
        - :rank:`string`
        - :rank plus color:`string`
        - :rank formatted:`string`
        - :prefix:`string`
        - :karma:`integer`
        - :exp:`integer`
        - :level:`integer`
        - :achievement points:`integer`
        - :quests completed:`integer`
        - :total kills:`integer`
        - :total wins:`integer`
        - :total coins:`integer`
        - :mc version:`string`
        - :first login:`integer`
        - :last login:`integer`
        - :last logout:`integer`
        - :last game:`string`
        - :language:`string`
        - :gifts sent:`integer`
        - :gifts received:`integer`
        - :is contributor:`boolean`
        - :rewards:`object`
        - :voting:`object`
        - :links:`object`
        - :stats:`object`

        **Params:**
        - :item:`string`

**Examples:**
```
import pytpixel
from pytpixel import player
        
user = player.User(playeruuid=player.get_uuid('oTh7nk'))
print(user.get_info('exp'))
print(user.get_info('gifts sent'))
```

        