********Welcome. In this wiki I will keep track of the Capstone Project for the Foundations of Data Science course given by Spring Board.

Here are the questions to frame the Proposal.

What is the problem you want to solve?
Who is your client and why do they care about this problem? In other words, what will your client DO or DECIDE based on your analysis that they wouldn’t have otherwise?
What data are you going to use for this? How will you acquire this data?
In brief, outline your approach to solving this problem (knowing that this might change later).
What are your deliverables? Typically, this would include code, along with a paper and/or a slide deck. 

Below the current 3 ideas for evaluation:

**Idea 1: New Throw Back**
* Problem: New "vintage" music is in the rise. How to place the new music within its historical context? Need to identify new music that "belongs" to a given year or decade period based on audio features not year of release to create a new recommendation classification.
* Customer: Music Recommendation Engine user that has predilections for music directly influenced by an specific year or decade, and is running out of old music to listen. The analysis would cause user to listen to new music/artists, instead of old music/artists, while remaining within the same "taste".
* Data: UCI [subset](http://archive.ics.uci.edu/ml/datasets/YearPredictionMSD) of the Million Song Dataset.
* Approach: Model a distribution of "unique" audio features by year/decade for older music (year under 2015). Classify music with year greater than 2015 according to the model.
* Deliverable: Web app that shows you list (or album visuals) of new artists/music that matches the year/decade selection.
-Ideally if new music/artists are evaluated the list will always update.
* Literature : [1](https://www.fbi.h-da.de/fileadmin/personal/i.schestag/Allgemein/BertEWL11-msd.pdf)

**Idea 2: Genre-benders**
* Problem: DJs trying to organize their collections and music recommendation systems trying to fine tune their playlists, have the need for a granular classification of tracks along the lines of a chosen genre ontology. Attention is given to fusion music, which tend not to fall within one genre or sub-genre. There is a need to create a classification system that identifies when tracks are beyond one genre/sub-genre type and fall into the fusion category and provide that category based on existing fusion tags.
* Customer: The eclectic listener that wants to explore the cross pollination of genres/sub-genres. This will improve the music discovery experience.
* Data: Use subset of [tagtraum](http://www.tagtraum.com/msd_genre_datasets.html) or/and [Top MAGD dataset](http://www.ifs.tuwien.ac.at/mir/msd/)
* Approach: Model co-occurences to define a learned ontology with focus on fusion tags, then apply on a new data sets.
* Deliverable: Fusion Discovery web app that allows input of 2 or more genres/sub-genres and provides fusion songs suggestions along with their tags.
* Literature: [1](http://www.tagtraum.com/download/schreiber_msdgenre_ismir2015.pdf) [2](http://www.tagtraum.com/download/schreiber_learnedgenreontologies_ismir2016.pdf) [3](http://www.music-ir.org/archive/papers/JCDL2011_Improving_Mood_Classification.pdf)

**Idea 3: Getting it On**
* Problem: Mood classification of music helps create playlists that extend the concept of custom beyond taste into real-time feelings. Lyrics, audio and social generated tags/classifications are useful to determine mood. A fairly useful playlist is a "Getting it On" playlist whose tracks can be qualified within romantic+seductive categories. Although what constitutes "Getting it On" is subjective, can an application be made that looks at someone's music collection and generates a list of the sexiest songs in that collection?
* Customer: People that want to make sure they have a  Go To playlist to set the mood. As music is shared with partners, this list will evolve to include partners songs also.
* Data: Subset of the [Last.fm](http://labrosa.ee.columbia.edu/millionsong/lastfm) data set with some modifications as suggested [here.](https://arxiv.org/ftp/arxiv/papers/1506/1506.05012.pdf)
* Approach: First develop a classifier to assign moods to songs. Tune assignment improve "Getting it On" mood prediction.
* Deliverable: Application that can get track information from local or online music personal database, compare with available tags, and generate a playlist of music top ranked to match mood wanted.
* Literature: [1](http://www.music-ir.org/archive/papers/JCDL2011_Improving_Mood_Classification.pdf)
