The tag JSON variable has to be a JSON object (Example: `"tag": {stuff}`). Each object in the tag has to use the following base, and be seperated by a comma:  
```
{ 
  "nbt_type": "TYPE", 
  "value": "VALUE" 
}
```  
The value `"nbt_type"` indicates what kind of value this tag contains. `"nbt_type"` can either be a number or a string. If a string is used it has to be spelled exactly like below, and in all caps.  
The following types are available:  
* 1. BYTE
* 2. SHORT
* 3. INTEGER
* 4. LONG
* 5. FLOAT
* 6. DOUBLE
* 7. BYTE_ARRAY
* 8. STRING
* 9. LIST: Usually only used to store one type of value.
* 10. COMPOUND: Follows the same rules as the root tag.  
  
***Example:***  
The following is an inventory NBT tag, representing an Iron Sword, named "Awesome Sword" and enchanted with Sharpness I:  
``` 
{ 
  "Count": { 
    "nbt_type": "BYTE", 
    "value": 1 
  }, 
  "Slot": { 
    "nbt_type": "BYTE", 
    "value": 0 
  }, 
  "Damage": { 
    "nbt_type": "SHORT", 
    "value": 0 
  }, 
  "id": { 
    "nbt_type": "SHORT", 
    "value": 267 
  }, 
  "tag": { 
    "nbt_type": "COMPOUND", 
    "value": { 
      "RepairCost": {
        "nbt_type": "INTEGER",
        "value": 2
      },
      "ench": {
        "nbt_type": "LIST",
        "value": [
          {
            "nbt_type": "COMPOUND",
            "value": {
              "id": {
                "nbt_type": "SHORT",
                "value": 16
              },
              "lvl": {
                "nbt_type": "SHORT",
                "value": 1
              }
            }
          }
        ]
      },
      "display": {
        "nbt_type": "COMPOUND",
        "value": {
          "Name": {
            "nbt_type": "STRING",
            "value": "Awesome Sword"
          }
        }
      }
    }
  }
}
```  
The following is an image of what the above example looks like when using the [In-Game NBTEdit](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/1286750-in-game-nbtedit-edit-mob-spawners-attributes-in) mod:  
![Mod example](http://mrspring.dk/images/nbt_example.png)