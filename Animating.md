To begin open the block bench file provided in block bench and you will be able to animate your player model.

![dplayermodels_gif](https://user-images.githubusercontent.com/97306922/175799921-c62d1804-bc36-40f5-b1c2-f4d23e03efed.gif)

(Version 1.2 will no longer require DenizenModelsConverter so this will change)
After being done animating generate your dmodel file using DenizenModelsConverter and put that file in "player_models/animations".

Afterwards do /pmodel reload.

Spawn your player model with 
- run pmodels_spawn_model def.location:<player.location> def.player:<player[FutureMaximus]> save:spawned
- define player_model <entry[spawned].created_queue.determination.first>

Animate your player model with
- run pmodels_animate def.root_entity:<[player_model]> def.animation:my_custom_animation
