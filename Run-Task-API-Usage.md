## Spawn the player model
- run pmodels_spawn_model def.location:<player.location> def.player:<player[FutureMaximus]> save:spawned
- define root <entry[spawned].created_queue.determination.first>
## Spawn the player model that only shows for one player (useful for cutscenes)
- run pmodels_spawn_model def.location:<player.location> def.player:<player> def.show_to:<player[FutureMaximus]> save:spawned
- define root <entry[spawned].created_queue.determination.first>
## Move the player model
- teleport <[root]> <player.location>
- run pmodels_reset_model_position def.root_entity:<[root]>
## Start an automatic animation
- run pmodels_animate def.root_entity:<[root]> def.animation:idle def.lerp_in:<duration[1s]> def.reset:false
## End an automatic animation
- run pmodels_end_animation def.root_entity:<[root]>
## Move the player model to a single frame of an animation (timespot is a decimal number of seconds from the start of the animation)
- run pmodels_move_to_frame def.root_entity:<[root]> def.animation:idle def.timespot:0.5
## Change skin of player model
- run pmodels_change_skin def.player:<player[Max]>or<npc[Bob]> def.root:<[root]>
## Remove the player model
- run pmodels_remove_model def.root_entity:<[root]>
## Remove external parts of player model
- run pmodels_remove_external_parts def.root_entity:<[root]>