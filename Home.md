

March 2nd, 2017 

THIS WIKI CONTAINS PROVISIONAL INFO ON HOW TO USE THE DEVELOPMENT VERSION OF S-MATCH DIVERSICON,
WHICH IS INCLUDED IN THE NIGHTLY SNAPSHOT RELEASE OF S-MATCH-UTILS 2.0 


This is an implementation of linguistic oracle that allows to read from SQL databases in <a href="http://diversicon-kb.eu/manual/diversicon-core/latest/DiversiconLMF.html" target="_blank">Diversicon LMF format</a> (which in turn derives from <a href="https://dkpro.github.io/dkpro-uby/" target="_blank">DKPro UBY</a>), 
To connect to a Diversicon database, you can select the  configuration  [s-match-synchronous-diversicon.xml](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/conf/s-match-synchronous-diversicon.xml) or [s-match-spsm-asymmetric-diversicon.xml](https://github.com/s-match/s-match-utils/blob/master/src/main/resources/conf/s-match-spsm-asymmetric-diversicon.xml). By default, if you attempt to create a mapping, S-Match will download from the internet a Diversicon Wordnet 3.1 database (it's ~42 Mb zipped) and store it in `USERHOME/.config/s-match/diversicon/cache` (once extracted, it can expand dynamically to up to 2 Gigabytes). The database will then be accessed in read-only mode. 

**_DO NOT MODIFY THE CACHED DATABASE !_** If you need to operate on custom databases, create instead new ones with the tool <a href="http://diversicon-kb.eu/manual/divercli" target="_blank"> DiverCli</a>.

**_DO NOT MODIFY A DATABASE WHILE S-MATCH GUI IS RUNNING!_** Doing so is likely to create unpredictable behaviour and crashes.

