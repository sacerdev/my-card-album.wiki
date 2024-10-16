## DTO
```
card
- id                -- int | the item id of the card
- name              -- string | slug name of the card ("PORING_CARD")
- title             -- string | the name of the card ("Poring Card")
- description       -- string | the description of the card
- use_script        -- string | the script that will apply when added to equipment (Grant Skills, add Stats...)
- use_equip_script  -- string | the script that will be executed when the item card is equipped (Increase HP, Increase SP...)
- unequip_script    -- string | the script that will be executed when the item card is unequipped (Decrease HP, Decrease SP...)
- compound          -- string | the slot of the card (Weapon, Armor, Shield...)0
- is_boss           -- boolean | is the card a boss card?
- is_mvp            -- boolean | is the card a MVP card?
- episode           -- string | the episode the card was introduced ("1", "2", ... "17.1")
- illustrations     -- number | the amount illustrations of the card (1 is default, "2" for "<default>_2", etc)
```