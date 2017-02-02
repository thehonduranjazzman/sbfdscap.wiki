Data is coming from several places. The main location is [tgtraum](http://www.tagtraum.com/msd_genre_datasets.html)

The msd_tagtraum.cd1.cls, cd2.cls and cd2c.cls contain:

Song-level genre labels for MSD songs based on majority vote (or consensus for n=2).
#            '\t' = field separator
#            '\n' = line separator
#    Fields: trackId, majority-genre, minority-genre?

This data serves as ground truths on the genre & subgenre classification per trackID.

In the [MSD paper](http://ismir2011.ismir.net/papers/OS6-1.pdf) the list of fields used are (still figuring out the order):

analysis sample rate 
artist 7digitalid
artist familiarity 
artist hotttnesss
artist id 
artist latitude
artist location 
artist longitude
artist mbid 
artist mbtags
artist mbtags count 
artist name
artist playmeid 
artist terms
artist terms freq 
artist terms weight
audio md5
bars confidence
bars start 
beats confidence
beats start 
danceability
duration 
end of fade in
energy 
key
key confidence 
loudness
mode 
mode confidence
num songs 
release
release 7digitalid 
sections confidence
sections start 
segments confidence
segments loudness max 
segments loudness max time
segments loudness start segments pitches
segments start 
segments timbre
similar artists 
song hotttnesss
song id 
start of fade out
tatums confidence 
tatums start
tempo 
time signature
time signature confidence 
title
track 7digitalid 
track id
year


https://www.r-bloggers.com/my-new-r-package/