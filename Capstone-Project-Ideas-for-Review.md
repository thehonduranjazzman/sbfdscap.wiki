Welcome. In this wiki I will keep track of the Capstone Project for the Foundations of Data Science course given by Spring Board.

Here are the questions to frame the Proposal.

What is the problem you want to solve?
Who is your client and why do they care about this problem? In other words, what will your client DO or DECIDE based on your analysis that they wouldn’t have otherwise?
What data are you going to use for this? How will you acquire this data?
In brief, outline your approach to solving this problem (knowing that this might change later).
What are your deliverables? Typically, this would include code, along with a paper and/or a slide deck. 

Below the current 3 ideas for evaluation:

Idea 1: New Throw Back.
* Problem: New "vintage" music is in the rise. How to place the new music withing its historical context? Need to identify new music that "belongs" to a given year or decade period based on audio features, to create a new recommendation classification.
* Customer: Music Recommendation Engine user that has predilections for new music directly influenced by an specific year or decade, and is running out of old music to listen. The analysis would cause user to listen to new music, instead of old music, while remaining within the same "taste".
* Data: UCI [subset](http://archive.ics.uci.edu/ml/datasets/YearPredictionMSD) of the Million Song Dataset.
* Approach: Model a distribution of "unique" audio features by year/decade for older music (year<2015). Classify music with year>=2015 according to the model.
* Deliverable: Web app that shows you list (or album visuals) of new artists/music that matches the year/decade selection.
-Ideally if new music/artists are evaluated the list will always update.

Idea 2: 

