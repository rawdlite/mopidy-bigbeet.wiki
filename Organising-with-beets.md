# beet in a container

You can use beets inside the container like so:

     `docker exec mopidy beet ls Aphex Twin`

If you want to use beets on the host system, make sure you use the same version, same config, same plugins and have the path mapped identically. This is not recommended though. Better use the docker beets.
You could set an alias:

     `alias dbeet="docker exec mopidy beet"`

to keep the bigbeet database in sync to the beets library, you need to point beets to my plugin.

     `pluginpath: [~/.local/share/mopidy/bigbeet/beetsplug/]
      plugins: web lyrics edit duplicates bigbeet copyartifacts lastgenre missing fuzzy ftintitle info`

if you already have a beets library, you can scan it with

`docker exec mopidy mopidy bigbeet scan`

## Listing your music

You can define the output of a beet search with -f option.
This allows to add songs (or albums) to the playlist directly from the commendline like so.

     `dbeet ls artist:Aphex Twin -f 'file://$path' | mpc -h 192.168.2.4 -p 6600 add`

Note beet would find 'Dead Can Dance' when queriing for 'artist:CAN'.
See more about [beets queries](http://beets.readthedocs.io/en/latest/reference/query.html)

## Importing music

When beet is in doubt it asks for confirmation. This interactive behaviour does not work with our alias from above.You could enter the container like
     

     `docker exec -it mopidy /bin/bash -c 'beet import /data/music/Volumes/RAWs/music/CAN'`

after beets has done its job, it will call the bigbeet plugin to update mopidy bigbeet db.
You should see something along the lines of:

     `Album changed with id: 4930 with Krautrock
      Item changed with id: 37408 at /data/music/music_data/beets/C/Can/1974_Soon_Over_Babaluma/01-01_-_Can_-_Soon_Over_Babaluma_-_Dizzy_Dizzy.m4a``

beet import /data/music/Volumes/RAWs/music/CAN
When you change beets configuration options (like paths, rewrite, replace) files can moved around without retagging by using

   `beet import -A /path`

## Working with Genres

Genres are pulled by the [lastgenre plugin](http://beets.readthedocs.io/en/v1.3.17/plugins/lastgenre.html).
This **always** updates the genre when auto is set in the configuration which is the default.
This also applies when disabling beets autotagger with the -A option.
Use the command beet lastgenre [QUERY] to fetch genres for albums matching a certain query.
The whitelist 'genre.txt' defines which genres are valid. Say the 'shibuya-kei' genre is too specific for you, delete it in genre.txt and the parent in genre-tree.yaml is used instead which is j-pop.

To manually change the genre you need to provide the album option -a otherwise the genre of the tracks is changed.
This will not be reflected in the browse hierarchy of bigbeet.

  'beet modify -a genre:Aphex Twin  genre=IDM'