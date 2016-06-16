Checking the ambari services:

[[images/ambariwebui.png]]

In the docker shell
```
docker exec -it ambarim.cubis /bin/bash
```

This start a shell script in the ambari master host. Change the user to 'vora' and cd to the home directory. From the home directory start the spark-vora shell script. The --master option starts the shell on the ambari spark cluster.

```
su vora
cd ~
$SPARK_VORA_HOME/bin/start-spark-shell --master yarn-client
```

You can check the availability of the shell in the yarn-cluster resource manager webui:

[[images/yarnwebui.png]]


Paste following code:

```
import org.apache.spark.sql.SapSQLContext
val vc = new SapSQLContext(sc)
val testsql = """
  CREATE TABLE table001 (a1 double, a2 int, a3 string)
  USING com.sap.spark.vora
  OPTIONS (
  tablename "table001",
  paths "/user/vora/test.csv",
  hosts "ambarim.cubis",
  zkurls "ambaria1.cubis,ambaria2.cubis,ambaris.cubis:2181",
  nameNodeUrl "ambarim.cubis:8020"
)"""
vc.sql(testsql)
vc.sql("show tables").show
vc.sql("SELECT * FROM table001").show
```

This will read the test.csv file from the hdfs storage in the /user/vora directory. The file was already preloaded and available there.

[[images/sparkshellresult.png]]

Zeppelin notebook is installed as a component on the virtual environment and can be used to execute scala code on the vora script engine. It's more userfriendly and can be started in a webgui. The green bullet shows the zeppelin sever can access the spark/yarn environment and is able to run spark/vora scripts

[[images/zep1.png]]

When you create a new note. The zeppelin Notbook with integrated interpreter is started. The vora interpreter is available through %vora interpreter tag. Also %spark (spark scala), %pyspark (python spark), %sql (spark sql) can be used as tags in a zeppelin script block. Code entered in the script block will be interpreted in accordance to the tag. Entered code can be run against the enterpreter and the result is captured back in the notebook. It also allow to integrate markup (%md), javascript (%js), ... to create completely customized notebook and analysis story.

[[images/zep2.png]]



