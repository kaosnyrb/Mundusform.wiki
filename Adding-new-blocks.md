Block Format
```json
[
    ["hall",0,0,0],
    [-256,-256,512,512],
    ["DweFacadeHallSm1way01",0,0,0,128],
    [
        ["Skyrim.esm",348439,0,0,0,0,0,0,100]
    ],
    [
        [0,-256,0,128],
        [0,0,0,128],
        [0,256,0,128]
    ],
    [
        ["DweFacadeHallSm1way01",0,512,0,128,0]
    ]
]
```

The block format contains the following data:

# Block Type and Offset
```json
["hall",0,0,0],
```
The Generation Algorithm looks for blocks of certain types to build up the dungeon.
It goes "Entrance" -> "hall" -> "room" -> "hall" -> "exit".
It then closes off any remaining exits with "end" tiles
The bare minimum a set needs to have is an Enterance, a straight hall, a room and an exit.

# Bounding Box
```json
[-256,-256,512,512],
```
This is used to prevent blocks being placed on top of each other. It is the X,Y and the Width, Height.

# Entrance
```json
    ["DweFacadeHallSm1way01",0,0,0,128],
```
Each block needs an entrance. This tells Mundusform which tileset this piece can connect to.
There is also an Offset here that is the position of the entrance, however it is suggested to leave it as 0,0,0.

#formlist
```json
    [
        ["Skyrim.esm",348439,0,0,0,0,0,0,100]
    ],
```

The form list is a list of all the objects that make up this block. Anything that can be spawned using the placeatme command works.
The formid is a decimal representation of the form minus it's load order. This works the same as Undaunted Bounties:
https://github.com/kaosnyrb/Undaunted/wiki/Creating-new-bounties

We then have the x,y,z positions and x,y,z rotations in degrees. 
Currently x and y rotations are flakey and may not produce the desired results.
Finally is the scale of the object in percentage.

# Navmesh
```json
    [
        [0,-256,0,128],
        [0,0,0,128],
        [0,256,0,128]
    ],
```

# Exits
```json
    [
        ["DweFacadeHallSm1way01",0,512,0,128,0]
    ]
```