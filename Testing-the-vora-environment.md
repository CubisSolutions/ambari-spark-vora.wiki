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
  paths "/user/vora/test.csv"
)"""
vc.sql(testsql)
vc.sql("show tables").show
vc.sql("SELECT * FROM table001").show
```
