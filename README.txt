ENDLESS WAREHOUSE ART FOLDER
============================

Save your Blockbench files (.bbmodel) here. You never need to export glTF by
hand: tell Claude you saved something and it is imported into the game.

Folders (lower case, the same names the game uses):

  entities   machines, vehicles, doors        e.g. entities/forklift.bbmodel
  props      pallets, containers, benches,    e.g. props/pallet_cartons.bbmodel
             vent covers, home fixtures
  items      things held or on the floor      e.g. items/crowbar.bbmodel
  icons      inventory icons (.png)           e.g. icons/crowbar.png
  kit        rack frames, beams, columns,     e.g. kit/rack_beam.bbmodel
             building textures (.png)              kit/floor.png
  people     the body and first-person arms   people/body.bbmodel, people/arms.bbmodel
  sounds     .ogg or .wav                     e.g. sounds/fl_horn.ogg
  _reference scale models; never imported

THE FILE NAME DECIDES WHAT IT REPLACES. It must be the game's name for the
thing (lower case, underscores). The full list is in the game folder:
  docs/asset-list.md  and  art-source/missing-art.txt
A file whose name matches nothing is left alone and reported, so work in
progress under any other name is safe here.

Placeholders exported from the game for you to edit are named exactly like
the thing they replace. If you already have a file with that name, the
placeholder is saved beside it with _placeholder on the end.

Scale: 16 Blockbench units = 1 metre. Keep the facing the exported placeholder has (most face north; containers face south). The grid's centre is
on the floor under the middle of the model.

