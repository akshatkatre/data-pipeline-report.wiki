val path = "C:\\Users\\Downloads\\demo\\access.log"

val logs = spark.read.text(path)

val logAsString = logs.map(_.getString(0))

val df_fil = logAsString.filter(x => x.contains("30/Apr/2016") || x.contains("24/Nov/2016") || x.contains("07/Jul/2017")|| x.contains("08/Feb/2017") || x.contains("10/Sep/2017"))

//Export data of sample file

df_fil.coalesce(1).rdd.map(_.toString()).saveAsTextFile("C:\\Users\\aksha\\Downloads\\demo\\sample2")