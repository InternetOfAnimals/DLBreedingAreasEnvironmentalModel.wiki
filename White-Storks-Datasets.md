## Readonly Stork Datasets from Movebank (MPI Radolfzell)  

All white storks related datasets we received originate from [Movebank](www.movebank.org). This database is owned and maintained by the MPI Rudolfzell. Ornithologists store and share their study data in this database.   
The study datasets are provided as .csv  files (comma separated values). The attributes/column names in these datasets are described in the [Attribute Directory ](https://www.movebank.org/node/2381). All white stork datasets share the attributes 

* event-id
* timestamp
* tag-local-identifier
* individual-local-identifier
* location-long
* location-lat
* ground-speed
* height-above-ellipsoid (not in ws7431347.csv) 
* heading (not in ws150450794.csv) 

All stork datasets have been mad on IBM Cloud Object Storage accessible via IBM Cloud SQL Queryservice using the prefix sql/IoAData/csv/ws[study-id] in the SQL query. 

To reference these datasets in SQL Query Service SQL statement use the url cos://us-geo/sql/IoAData/csv/ws[studyid].csv (needs change)  
You also find the datasets on UtesCOS instance using the url cos://us-geo/6spd/IoAData/csv/ws[studyid].csv.(needs change)
 
List of all stork datasets :

* ws10157679.csv (9, no data reuse)
* ws10236270.csv (11, no data reuse)
* ws10449318.csv (38 animals , 181 tags , no data reuse ) 
* ws10449535.csv (10 animals ,  44 tags ;  no data reuse)
* ws10449698.csv (15 animals, 131 tags;  no data reuse )
* ws10596067.csv  (10 animals , 10 tags , no data reuse)  
* ws10763606.csv (5 animals , 5 tags , no data reuse) 
* ws150450794.csv (122 animals , 118 tags, no data reuse) 
* ws173641633.csv (4 animals , 4 tags ,no data reuse , to be excluded as the storks don't fly to Africa but Spain) 
* ws175720577.csv (8 animals , 8 tags ,no data reuse ) 
* ws212096177.csv ( 18 animals, 24 tags, no data reuse)
* ws21231406.csv (89 animals, 92 tags,  data are reused in ws332044860.csv)
* ws24442409.csv (37 animals, 37 tags, no data reuse) 
* ws25080521.csv (21 animals, 166 tags , no data reuse) 
* ws25166516.csv (21 animals, 20 tags, no data reuse) 
* ws332044860.csv ³ (to be removed due to reuse of ws21231406.csv )
* ws3726265.csv (6 animals , 20 tags, no data reuse) 
* ws560041066.csv (36 animals , 35 tags no data reuse) 
* ws7002955.csv (18 animals , 111 tags , no data reuse) 
* ws7431347.csv (229 animals , 119 tags, no data reuse )
* ws74496970.csv   (60 animals , no data reuse)
* ws76367850.csv (109 animals, 69 tags, no data reuse)  
* ws79206236.csv (8 animals, 10 tags , we may exclude this set as the paths do not really go to Africa but stay in Sicily)
* ws9493881.csv (17 animals, 16 tags, no data reuse, we may exclude this set as the storks stay in  Usbekistan)
* ws9648615.csv (42 animals , 78 tags, no data reuse )
* ws8863543.csv  (65 animals , 209 tags , no data reuse ) 

All together approximatelly 900 storks. 

³ Note, the dataset ws332044860.csv is a subset of ws21231406.csv . The respective study restricts the investigated individuals to  the time frame for spring migration. For our purpose the subset will be removed. We will also remove the dataset with flight routes not going towards Africa at all. 

So We will remove the data sets :  
* ws332044860.csv
* ws173641633.csv
* ws79206236.csv 
* ws9493881.csv

The final list of include study datasets then is : 
* ws10157679.csv (Tunesia, inactive since 2015)
* ws10236270.csv (Armenia, inactive since 2018)
* ws10449318.csv (North Africa, active)
* ws10449535.csv (North Africa,inactive since 2016)
* ws10449698.csv (North Africa, active)
* ws10596067.csv (Africa, inactive since 2016)
* ws10763606.csv (Africa,inactive since 2015)
* ws150450794.csv (Africa,inactive since 2013 )
* ws175720577.csv (Africa,active )
* ws212096177.csv (North West Africa , active)
* ws21231406.csv (West and Central Africa, active)
* ws24442409.csv (West and East Africa, active)
* ws25080521.csv (West and East Africa ,active)
* ws25166516.csv (East Africa, inactive since 2015)
* ws3726265.csv (East Africa (from Israel) ,inactive since 2014 )
* ws560041066.csv (East Africa, inactive since 2016)
* ws7002955.csv (East Africa, inactive since 2015)
* ws7431347.csv (West and East Africa, active)
* ws76367850.csv (West Africa, active)
* ws9648615.csv(West Africa, active)
* ws8863543.csv (East Africa, active)
* ws74496970.csv (West and East Africa, inactive sind 2014)

   

## Mapping of the descriptive study name to the study id   
| studyname | studyid  	|
|---	|---	|
| Eastern flyway spring migration of adult white storks (data from Rotics et al. 2018) | 560041066 |
| Fall migration of white storks in 2014 | 332044860 | 
| Fall migrations of juvenile vs. adult white storks (data from Rotics et al. 2016) | 150450794 | 
| HUJ MPIO White Stork E-Obs | 8863543 |
| HUJ MPIO White Stork GSM 2013 | 10449698 |
| HUJ MPIO White Stork GSM E-Obs | 7002955 | 
| HUJ MPIO White Stork Israel | 3726265 | 
| HUJ MPIO White Stork Israel GPRS 2014 (no data) | 21172390 | 
| LifeTrack White Stork Armenia | 10236270 | 
| LifeTrack White Stork Bavaria | 24442409 |
| LifeTrack White Stork Greece Evros Delta | 10449535 | 
| LifeTrack White Stork Kosova | 175720577 | 
| LifeTrack White Stork Loburg | 10449318 | 
| LifeTrack White Stork Moscow | 10596067 | 
| LifeTrack White Stork Oberschwaben 2014-2016 | 212096177 | 
| LifeTrack White Stork Poland | 10763606 | 
| LifeTrack White Stork Poland ECG | 25166516 | 
| LifeTrack White Stork Rheinland-Pfalz | 76367850 | 
| LifeTrack White Stork SAfrica (no data) | 8008999  | 
| LifeTrack White Stork Sicily | 79206236 | 
| LifeTrack White Stork Spain Donana | 9648615 | 
| LifeTrack White Stork SW Germany 2014-2018 | 21231406 | 
| LifeTrack White Stork Tunisia | 10157679 | 
| LifeTrack White Stork Uzbekistan | 9493881 | 
| LifeTrack White Stork Vorarlberg | 173641633 | 
| MPIO Argos white stork tracking (1991-2018) | 7431347 | 
| MPIO white stork lifetime tracking data (2013-2014) | 74496970 |  
| White Stork Loburg 2014 | 25080521 | 

## Consolidated White Storks Dataset 

The source data sets have different sets of columns. but there is a common set of columns found in all datasets 

* event-id (*)
* timestamp (*)
* tag-individual-identifier (*)   
* tag-local-identifier (*)
* location-long (*)
* location-lat (*)
* ground-speed
* height-above-ellipsoid
* heading

Columns marked with (*) were required, i.e. rows without values for these columns were rejected.

First the individual data sets were normalized using IBM Cloud SQL Query. To get rid of unnecessary columns and potential rows without values in required columns I used the following SQL statement:

    SELECT `event-id`, timestamp, `tag-local-identifier`, `tag-individual-identifier`, `location-long`, `location-lat`, 
           `ground-speed`, `height-above-ellipsoid`, heading 
    FROM   cos:/6spd/ws<studyid>.csv STORED AS CSV 
    WHERE  `event-id` IS NOT NULL AND timestamp IS NOT NULL AND `tag-local-identifier` IS NOT NULL AND 
           `tag-individual-identifier` IS NOT NULL AND `location-long` IS NOT NULL AND `location-lat` IS NOT NULL 
    INTO   <temporary COS location> STORED AS CSV``

Two original datasets had to be handled differently, since ws150450794.csv did not contain the heading column and ws7431347.csv did not contain the height-above-ellipsoid column. They were normalized using the following SQL statements respectively:

    SELECT `event-id`, timestamp, `tag-local-identifier`,`tag-individual-identifier`, `location-long`, `location-lat`, `     
  ground-speed`, `height-above-ellipsoid`, '' AS heading FROM cos://us-geo/sql/IoAData/csv/ws150450794.csv STORED AS CSV WHERE `event-id` IS NOT NULL AND timestamp IS NOT NULL AND `tag-local-identifier` IS NOT NULL AND `tag-individual-identifier` IS NOT NULL AND `location-long` IS NOT NULL AND `location-lat` IS NOT NULL INTO <temporary COS location> STORED AS CSV`

`SELECT `event-id`, timestamp, `tag-local-identifier`, `location-long`, `location-lat`, `ground-speed`, '' AS `height-above-ellipsoid`, heading FROM cos://us-geo/sql/IoAData/csv/ws7431347.csv STORED AS CSV WHERE `event-id` IS NOT NULL AND timestamp IS NOT NULL AND `tag-local-identifier` IS NOT NULL AND `location-long` IS NOT NULL AND `location-lat` IS NOT NULL INTO <temporary COS location> STORED AS CSV`


Since all data sets in <temporary COS location> now have the same set of columns they can be consolidated to one dataset using the wildcard notation *:

`SELECT `event-id`, timestamp, `tag-local-identifier` , `tag-individual-identifier` ,`location-long`, `location-lat`, `ground-speed`, `height-above-ellipsoid`, heading FROM <temporary COS location>* STORED AS CSV INTO cos://us-geo/6spd/AllStorks-CommonColumns.csv JOBPREFIX NONE STORED AS CSV`

We also created a consolidated parquet dataset which is partitioned by tag:

`SELECT `event-id`, timestamp, `tag-local-identifier`, `tag-individual-identifier`, `location-long`, `location-lat`, `ground-speed`, `height-above-ellipsoid`, heading FROM <temporary COS location>* STORED AS CSV INTO cos://us-geo/6spd/AllStorks-CommonColumns.parquet JOBPREFIX NONE STORED AS PARQUET PARTITIONED BY (`tag-individual-identifier`)`


Consolidated dataset with data from all white stork studies containing the common columns can be found now at

* **cos://us-geo/6spd/AllStorks-CommonColumns.csv**
* **cos://us-geo/6spd/AllStorks-CommonColumns.parquet**.   

Everyone in the extended SixthSense team has access to this bucket. Please use the data set for read-only. 


##  Data Quality 

During the exploration of the data (see Notebook Data Exploration) we noticed that there are not explainable gaps in the data. It looked as if the same tagged individual during some time windows stopped sending data.  

After a discussion with Sarah Davidson we noticed that we had downloaded one of the bigger data sets (23 GB) incompletely which was the cause of the  gaps we observed and went away after reload. 
 