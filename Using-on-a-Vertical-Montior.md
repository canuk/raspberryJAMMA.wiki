You just downloaded 3.7, how do you switch it to use your vertical monitor?

Uncomment the line `display_rotate=2` in `/boot/config.txt`

I have some typically horizontal games, which I put into `/boot/roms/mame-172`

    cd ~/.advance/
    mv mame.ini mame.ini.bak
    mv mame.ini.lowResVert mame.ini

Convert Attract Mode to Vertical

`nano ~/.attract/config/attract.cfg`

To have the PacMan style menu, vertically, the layout needs to be `AttracMan_vert`

There isn’t any config named that, just `AttracMan` but it looks like adding `_vert` to the name turns it vertical.

I've found that changing that attract.cfg file too much can make the launcher disappear, not sure why yet.

Once you change attract-mode to vertical though, then it launches the games rotated...

