It possible that the bots don't work on some maps, because nodes files was not created, or because the map is new.

First
-----
 * Do not try to create a navigation file too complicate. This can crash the game.
 * For configure bots, you need to make one file .nav (navigation) and one .cmp (camp)

Globaly
--------

Start a map

`map gold`

Open console (`DEL` or `~`)

`sv makenodes` delete .nav file to create a new.

`sv editnodes` edit .nav file for make a way where the bot will navigate on the map.

`sv campspot` edit .cmp file for make a spot, where the bot will camp on the map.


`sv savenodes` Save all your modifications.

Now restart the map without forgot to set bots

```
set bot 1
set alliedlevel 4
set axislevel 4
set maxclient 8
gamemap gold
```

[Youtube video](https://www.youtube.com/watch?v=fz1jIlCtmdU)

[More information here](http://www.ddaydev.com/forum/viewtopic.php?f=2&t=7280)
