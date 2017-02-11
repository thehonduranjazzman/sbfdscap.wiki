The data was provided in h5 files. Organized within folders. There is one file per track.

To read the files I used the h5 package.

Using the following I was able to start exploring the files:

Opening the file
> track <- h5file(name = "TRAAAAW128F429D538.h5", mode = "a")
> track
H5File 'TRAAAAW128F429D538.h5' (mode 'a')
+ analysis
+ metadata
+ musicbrainz
A CLASS
A FILTERS
A PYTABLES_FORMAT_VERSION
A TITLE
A VERSION 

Setting a list of datasets to explore.
track_dset_list <- list.datasets(track)

Exploring dimensions and content of data sets via:
> str(track[track_dset_list[1]])

Formal class 'DataSet' [package "h5"] with 7 slots
  ..@ name       : chr "bars_confidence"
  ..@ datatype   : chr "d"
  ..@ dim        : num 83
  ..@ maxdim     : num 1.84e+19
  ..@ chunksize  : num 1024
  ..@ compression: chr [1:2] "UNKNOWN" "H5Z_FILTER_DEFLATE"
  ..@ pointer    :<externalptr> 

> readDataSet(track[track_dset_list[1]])

 [1] 0.643 0.746 0.722 0.095 0.091 0.362 0.465 0.204 0.129 0.618 0.192 0.053 0.855 0.236 0.616 0.008 0.113
[18] 0.155 0.027 0.593 0.707 0.453 0.434 0.059 0.994 0.727 0.442 0.489 0.861 0.007 0.019 0.180 0.280 0.070
[35] 0.008 0.190 0.100 0.038 0.074 0.076 0.185 0.002 0.023 0.074 0.393 0.163 0.119 0.048 0.119 0.006 0.021
[52] 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000
[69] 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000 0.000

> str(track[track_dset_list[14]])

Formal class 'DataSet' [package "h5"] with 7 slots
  ..@ name       : chr "songs"
  ..@ datatype   : chr "t"
  ..@ dim        : num 1
  ..@ maxdim     : num 1.84e+19
  ..@ chunksize  : num 37
  ..@ compression: chr [1:2] "UNKNOWN" "H5Z_FILTER_DEFLATE"
  ..@ pointer    :<externalptr> 

> list.attributes(track[track_dset_list[14]])

 [1] "CLASS"         "FIELD_0_FILL"  "FIELD_0_NAME"  "FIELD_10_FILL" "FIELD_10_NAME" "FIELD_11_FILL"
 [7] "FIELD_11_NAME" "FIELD_12_FILL" "FIELD_12_NAME" "FIELD_13_FILL" "FIELD_13_NAME" "FIELD_14_FILL"
[13] "FIELD_14_NAME" "FIELD_15_FILL" "FIELD_15_NAME" "FIELD_16_FILL" "FIELD_16_NAME" "FIELD_17_FILL"
[19] "FIELD_17_NAME" "FIELD_18_FILL" "FIELD_18_NAME" "FIELD_19_FILL" "FIELD_19_NAME" "FIELD_1_FILL" 
[25] "FIELD_1_NAME"  "FIELD_20_FILL" "FIELD_20_NAME" "FIELD_21_FILL" "FIELD_21_NAME" "FIELD_22_FILL"
[31] "FIELD_22_NAME" "FIELD_23_FILL" "FIELD_23_NAME" "FIELD_24_FILL" "FIELD_24_NAME" "FIELD_25_FILL"
[37] "FIELD_25_NAME" "FIELD_26_FILL" "FIELD_26_NAME" "FIELD_27_FILL" "FIELD_27_NAME" "FIELD_28_FILL"
[43] "FIELD_28_NAME" "FIELD_29_FILL" "FIELD_29_NAME" "FIELD_2_FILL"  "FIELD_2_NAME"  "FIELD_30_FILL"
[49] "FIELD_30_NAME" "FIELD_3_FILL"  "FIELD_3_NAME"  "FIELD_4_FILL"  "FIELD_4_NAME"  "FIELD_5_FILL" 
[55] "FIELD_5_NAME"  "FIELD_6_FILL"  "FIELD_6_NAME"  "FIELD_7_FILL"  "FIELD_7_NAME"  "FIELD_8_FILL" 
[61] "FIELD_8_NAME"  "FIELD_9_FILL"  "FIELD_9_NAME"  "NROWS"         "TITLE"         "VERSION"   
   
> h5attr(track[track_dset_list[14]], "FIELD_12_NAME")

[1] "idx_segments_confidence"

> h5attr(track[track_dset_list[14]], "FIELD_12_FILL")

[1] 0
> 




