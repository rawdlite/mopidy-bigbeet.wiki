# Towards a better browsing experience

With an extensive local collection browsing becomes an issue. Genres seem to be the logical entry point, yet when autotagging your files with lastgenre etc. you possibly end up with a couple hundred genres, some of which you never heard of. Well at least it is like that for me. Or it used to be.
Now i have:
## 1 Subgenres
Genres can be hierarchically structured like so:
- electronic music
- - All Artists
- - idm
- - - All Artists
- - - breakcore
- - trip hop

The 'All Artists' directory shows a a flat list of all artists of the top genre.
The exact behavior can be customized with a whitelist file 'genre.txt' and a canonicalization tree 'genre-tree.yaml' 

## 2 dynamic grouping
Even with a hierarchical genre structure you might end up with too many entries in a folder to conveniently browse it. When organising and tagging your collection with beets (http://beets.io) there is a tag 'grouping', that can be used to cluster your collection to your liking.
Now whenever and only if more than 30 entries are found below a directory the entries are clustered by groups.
- electronic music
- - : Audiophile
- - : Chillout
- - All Artists

You can group by what ever works best for you.
I use lower case for genres and Uppercase for groupings.

## 3 alternate browse structure
The most common browse structure genre:artists:albums:tracks does not work well for some types of audio files.
Radio plays,compilations, singletons are better with a different browse structure.
Dynamic grouping helps to get them nicely clustered.

Futher entry points like

Label
(Classical) Composer
Format
Samplerate
Release Year
etc.
If this got you interested, you can use my docker image to give it a try.

[docker-mopidy](https://github.com/rawdlite/docker-mopidy/wiki)

# Using beets and mopidy

### Play Songs from the commandline

You can add the result of a beets query to mopidy tracklist like so:
 
    beet ls -f 'file://$path' artist:Brian Eno album:Before And After Science | mpc add