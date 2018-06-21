**Prerequisites**
   * Install java8(JDK1.8).
   * Install MySQL or any RDBMS (optional).
   * Install Hadoop.

**Apache Hive Installation Process**
* Download latest stable version of Hive from this link http://www.apache.org/dyn/closer.cgi/hive
* Extract the downloaded tar file with this command **tar -xvf "downloaded tar file"**
* Move extracted file to; your working directory (ex: BigData).
* Set environment variable in .bashrc file to access hive globally
   * export HIVE_HOME=/path to hive/
   * export PATH = $PATH:$HIVE_HOME/bin
* Run **source .bashrc**.
* Run **which hive** to check weather hive is configured properly or not.
* Go to hive **conf** folder (cd /path to hive/conf)
* Open _hive-site.xml_.
* Configure these below parameters.

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>

<configuration>
<!- to verify hive metastore schema -->
<property>
    <name>hive.metastore.schema.verification</name>
    <value>false</value>
</property>
<!- metastore installed hostname and port number -->
<property>
	<name>hive.metastore.uris</name>
	<value>thrift://localhost:9083</value>
</property>
<!- connection url to connect MySQL and store hive meta data in DB called _hmstore_-->
<property>
	<name>javax.jdo.option.ConnectionURL</name>
	<value>jdbc:mysql://localhost:3306/hmstore</value>
</property>
<!- RDBMS driver name -->
<property>
	<name>javax.jdo.option.ConnectionDriverName</name>
	<value>com.mysql.jdbc.Driver</value>
</property>
<!- username which is created in MySQL (any RDBMS) -->
<property>
	<name>javax.jdo.option.ConnectionUserName</name>
	<value>hive</value>
</property>
<!- Password for the above user -->
<property>
	<name>javax.jdo.option.ConnectionPassword</name>
	<value>hive</value>
</property>
</configuration>
