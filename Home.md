Use of Distributed cache with example
implement avg of numbers using mapreduce
speculative executiion
hadoop framework
use of HA node
use of secondaryname node
difference b/w pig & hive
difference b/w manage & external table
different types of join in hive

Sorting:Making similar keys at one location is known as Sorting
shuffling:the intermediate output of the mapper is sorted and sent across to the reducers is known as  shuffling
----------------------------------

map join in hive
uber mode
explain worldcount prb
flow of map & reduce
differnce between order n short by
compression data in hive
----------------------
can we control number of mapper in mapreduce
define to run number of mapper in sqoop
why do we use -m option in sqoop
if -m  option used in sqoop to control mapper then why number of mapper can't be control in mapreduce
what is the use of $condition in sqoop ---If you want to import the results of a query in parallel, then each map task will need to execute a copy of the query, with results partitioned by bounding conditions inferred by Sqoop. Your query must include the token $CONDITIONS which each Sqoop process will replace with a unique condition expression
differece b/w sort by and order by
is it order by recommended in hive
how to tune hql in hive
what is map join in hive
is Union support in hive : No
is Uion ALL support in hive:
How to get distinct rows in hive when we are using Union All
	--The UNION keyword by itself is the same as UNION DISTINCT.Because eliminating duplicates can be a memory-intensive process for a large result set, prefer UNION ALL where practical.Before Hive 1.2.0, only UNION ALL (bag union) is supported. UNION (or UNION DISTINCT) is supported since Hive 1.2.0
to get Minus(A-B) result b/w two hql in hive
	---SELECT t1.id FROM table1 t1 LEFT OUTER JOIN table2 t2 ON (t1.id=t2.id) WHERE t2.id IS NULL;
number of partitions in hive and differences
	--dynamin & static
partition is logical or physical
	-- physical
how can be passed all data using single mapper
------------------------------
shuffling and shorting
number of shuffling and sorting
how to current date in hive : select from_unixtime(unix_timestamp());
to change all column data types in hive
number of mapper n reducer in case of select * from <tabl> and Select col1,col2 from <tabl>

map-reduce - Mapper --> Combiner --> Shuffling/Sorting --> Partitioner --> Reducer 
What do sorting and shuffling do?

Sorting and shuffling are responsible for creating a unique key and a list of values. Making similar keys at one location is known as Sorting. And the process by which the intermediate output of the mapper is sorted and sent across to the reducers is known as Shuffling