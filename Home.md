##HADOOP - SAP HANA integration [@Cubis](http://www.cubis.be/)

###1. Introduction

Since the GA of SAP HANA VORA, we at Cubis decided to start looking how we can integrate these two platforms together and start building up experience in these evolving platforms. The idea behind this projects is:
- Setup several business cases to prove the interaction between HADOOP/SPARK/VORA and HANA
- Setup a minimal infastructure to support demoing the business cases

###2. Infrastructure

The desired infrastructure should be easily deployable and usable on laptap as well as on Cloud infrastructure like AWS or GCP. But the initial focus is to have it running on a laptop

####2.1 Required Components (steered by SAP HANA VORA)
* HDFS 2.7.1
* Zookeeper 3.4.6
* Spark 1.5.2
* Yarn cluster manager 2.7.1
* Zeppelin v0.5.6 (optional)
* Ambari 2.2
* SPARK HANA VORA for AMBARI 1.2

####2.2 OS toolset
* Docker 1.9 with UBUNTU 14.04 base, to host the infrastructure on a laptop (Linux, Windows and Apple OS supported). Should be flawlessly deployable also on AWS and GCP that both support Docker.
* Development platform Ubuntu 15.10





### 3. Business Cases:




