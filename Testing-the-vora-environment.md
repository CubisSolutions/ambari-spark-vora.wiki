In the docker shell
```
docker exec -it ambarim.cubis /bin/bash
```

This start a shell script in the ambari master host. Change the user to 'vora' and cd to the home directory. From the home directory start the spark-vora shell script

```
su vora
cd ~
$SPARK_VORA_HOME\bin\
```