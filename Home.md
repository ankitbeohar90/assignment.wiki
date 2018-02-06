Welcome to the assignment wiki!

**Introduction: -** We have a travel agency data basically hotel booking, customer and hotel metadata. Using this we must create few dataset and give it to data analysts.

**Approach: -** Assume data is in some location in terms of csv files booking.csv, customer.csv and hotel.csv and separator is pipe (|). To consume this data, we are using Spark and create output files. In spark we are using Dataframe API.
Technology Stack: - Spark 2.2, Scala, Eclipse Scala IDE, Maven, Cloudera 5.12 VM.

**Development: -** Using Spark read file through .read() method for all files and create temp tables and run sql query to get the desired output. We can also use .readStream() to read files from directory which is continuously updating dummy code for it also is in the code. This concept called Structured Streaming in Spark and came in Spark 2.x only.
Calling all three development guideline into metrics:
**metricA: -** A dataset containing the interval between booking and stay date per customer gender, age and hotel country.
**metricB: -** A dataset containing the stay length (duration between stay start and stay end) by city and country.
**metricC: -** A dataset containing the stay length by age and gender.

**How to Run: -** There are two ways one pull code in IDE and run as a application else run on Spark machine through spark-submit command is: - ./bin/spark-submit --class CSVReader assignment-common-0.0.1-SNAPSHOT.jar <booking file name> <hotel file name> <customer file name> <metricA file name> <metricB file name> <metricC file name>.

 **Business Insights: -** 
* From metricA we get interval based on customer, so we can push them some recommendation like cab booking on discounted rate, places to visit nearby (link suggested of our site for booking) etc but again depends on chosen marketing strategy (seasonal, call-to-action etc) for campaign.
* From metricB we will have longer stay by city and country so then we can run RE (recommendation engine) and give ads on our site to grasp more customer and also we can target more hotels of particular city and negotiate commission charges and try to on board them on our site.
* From metricC we can target our perticular age and gender group and again give them better offer/combo offers like book hotel with spa facility or casino night or recommend some events based on age group.

**Future Enhancements: - **
* It will be more efficient if we push output data into any retention platform like HIVE, Cassandra etc.
* We can schedule spark job on any scheduler (cron, oozie) based on our data frequency, load. 
* We need to decide server configuration (no. of nodes etc.) and job configuration (in spark-submit no of executor, core) based on data load to avoid latency.
* Use of spark-sql is more efficient also easy develop and maintain, if any error occurred on run time or want to check data quality we can pull data from intermediate stages and create dump file and take a decision that’s why in code not much exception thrown.
* Here is couple of link of my old write-up to support above point: - https://www.slideshare.net/AnkitBeohar/spark-optimization , https://www.slideshare.net/AnkitBeohar/spark-rdd-vs-data-frame-vs-dataset.
* I have used coalesce to combine all partition data and create one file but its better to avoid it and recommended to follow #1.
* We can also derive couple of metrics more like segment hotel based on rating and recommend those to target customers, segment customer based on birth date and find upcoming birthday so then we can recommend them to nice trip plans etc.

**Feedback Queries: -** Here try to explain feedback queries which I got and after have enhanced my code.

* 	**Logging/Monitoring: -** In big data we prefer minimum custom logging because of distributed in nature if we put this there will be much network I/O to push all logging in the file, that’s the one of the reason to use workflow management tools like oozie, ni-fi etc. I also faced this scenario in my big data beginning where I put logging in MR job and its taking so much time once I remove it performance just simply increased, also same scenario happened with my colleague with Spark and EMR. So did minimum logging in code and not created separate log file we can see in spark log itself.

* 	**Design Pattern: -** In this assignment there is limited scope of design pattern however try to implement Builder kind a design pattern in this.

* 	**Data Volume: -** To handle large dataset first we need to write better code means how you read your data (less shuffling, using cache efficiently that’s already take care in Dataframe and Dataset) and in what frequency, based on our jobs run time we can schedule it and decide SLA and how we can optimize our spark job is described above. Second thing in system level means how many executor, core we should decide for our spark job that we can do better after first run. Next are we using data locality concept i.e. if our source data and consumer is in the same server that’s better less network I/O we will face.
