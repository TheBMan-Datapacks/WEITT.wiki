inside of your wawla function, write a command like this:

> execute as @e[tag=waila_raycast,sort=nearest] at @s if block ~ ~ ~ <block_id> run title @p actionbar ["",{"text":">(Block) | (Datapack)","color":"green","bold":true}]

replace block id with the id of a block(grass_block), replace block with the block(Grass Block), and replace Datapack with the name of your datapack.

If you would prefer to test for the entity at your block, you can use a command like this:

> execute as @e[tag=waila_raycast,sort=nearest] at @s if entity @e[name=(entity_name),distance=..1] run title @p actionbar > ["",{"text":"(block) | (Datapack)","color":"green","bold":true}]

please replace (entity_name) with the name of your enity




