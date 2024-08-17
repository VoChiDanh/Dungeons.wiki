```
name: "&aExample Dungeon" #Dungeon display mame
world: ExampleDungeonWorld #Dungeon world mame
lives: 3 #Lives in dungeon
times: 
  start: 5 #Times to start dungeon
  complete: 5 #Times to close dungeon when complete
location:
  join: -9;114;-433 #Location teleport player when dungeon start
  complete: world;-9;114;-433 #Location teleport player when dungeon complete
requirements:
  info: #Placeholder Requirements
    - "%bbm_level%;>=;3" #Player level need higher or equals 3
    - "%bbm_level%;<=;7" #Player level need lower or equals 7
  item:
    - "MMOITEMS;MATERIAL;DUNGEON_TICKET;1" #Requirement item to join
  info_lore:
    - "&bLevel range 3 to 7" #Show when player doesn't meet req
  item_lore:
    - "&bx1 Dungeon Ticket" #Show when player doesn't meet req
commands:
  join:
    - "eco give %player_name% 1000" #Command on join
  complete:
    - "eco give %player_name% 1000" #Command on complete
stages:
  stage_1: 
    id: reach_location #stage id
    location: -19;114;-483 #Should edit ingame ^^
    distance: 5
  stage_2:
    id: v_kill_mob
    type: ZOMBIE
    amount: 3
    pre_stage: #about this, on stage kill mob you will need spawn mob. Pre stage will do action spawn mob for you
      id: v_spawn_mob
      type: ZOMBIE
      amount: 3
      location: -19;114;-483
  stage_3:
    id: mm_kill_mob
    type: MONSTER_COAL
    amount: 3
    pre_stage:
      id: mm_spawn_mob
      type: MONSTER_COAL
      amount: 3
      location: -19;114;-483
```