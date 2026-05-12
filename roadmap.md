# SAM3D for stationary objects


# Data: HD-EPIC (primary annotation) + EPIC (potentially for/using ROHIT annotation)


# Road Map

1. Identify and visualise the set of possible objects, from the same video (is _same video_ a restriction?).
    - This step is to confirm the feasibility
    - After this step, we have a folder of `<vid>/<obj>/{frame_xxx1, frame_xxx2}`
    - We should probably devise a rule/scheme for keeping worthy objects.
2. SAM3D on identified objects.
    - Possibly this: https://github.com/devinli123/MV-SAM3D
    - We need to masks.
        - https://github.com/hd-epic/hd-epic-annotations/blob/main/scene-and-object-movements/mask_info.json

    - Open Question: how to put the object back to the scene? (alignment w.r.t the digital-twin).


# Expanded Step 1

Assoc info here https://github.com/hd-epic/hd-epic-annotations/blob/main/scene-and-object-movements/assoc_info.json


# TODO

## Cibo:

[ ] sam3d env
[ ] sam3d example forward, single frame
[ ] mv-sam3d forward, multi-frame