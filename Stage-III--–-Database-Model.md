Initial database size (approximate number of records)
* About 74 audio files

Types and average number of searches
* Types of Searches
  * Location
  * Religion
  * Year
  * Name
* Average number of searches
  * Maximum of 25 queries per day, most likely around an average of 10-15 queries

Relationships:
* Users CAN MAKE Comment
  * 1:N
* Comment COMMENTS ON Audio_File
  * 1:N
* Users CAN SUGGEST EDITS ON Audio_File
  * M:N
* Admins CAN CREATE A Moderator
  * N:1
* Tag DEFINES CHARACTERISTIC OF Audio_File
  * M:N

Please go [here](https://github.com/martis36/transcriptDB/blob/main/CAB%20Docs/Stage%20III%20-%20Database%20Model%20Edited%204_11_21.pdf) to view our Database Model and Relational Mapping