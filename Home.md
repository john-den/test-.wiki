Welcome to the test- wiki!

<?xml version="1.0"?>

-<project xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://maven.apache.org/POM/4.0.0">

<modelVersion>4.0.0</modelVersion>

<groupId>com.abc.pdr.etl</groupId>

<artifactId>pdr-memberETL</artifactId>

<version>1.0.0</version>

<name>PDR Member ETL App</name>

<description/>

<inceptionYear>2017</inceptionYear>


-<repositories>


-<repository>

<id>cloudera</id>

<url>https://repository.cloudera.com/artifactory/cloudera-repos/</url>

<name>Cloudera Repositories</name>


-<snapshots>

<enabled>false</enabled>

</snapshots>

</repository>


-<repository>

<id>central</id>

<url>http://repo1.maven.org/maven2/</url>


-<releases>

<enabled>true</enabled>

</releases>


-<snapshots>

<enabled>false</enabled>

</snapshots>

</repository>

</repositories>


-<licenses>


-<license>

<name>abc Proprietary and Confidential</name>

<url>http://www.abc.com</url>

<distribution>abc Project repository</distribution>

</license>

</licenses>


-<properties>

<maven.compiler.source>1.8</maven.compiler.source>

<maven.compiler.target>1.8</maven.compiler.target>

<encoding>UTF-8</encoding>

<jasypt.version>1.9.2</jasypt.version>

<scala.tools.version>2.10</scala.tools.version>

<scala.version>2.10.5</scala.version>

<spark.version>1.6.0-cdh5.8.3</spark.version>

</properties>


-<dependencies>


-<dependency>

<groupId>org.apache.spark</groupId>

<artifactId>spark-core_${scala.tools.version}</artifactId>

<version>${spark.version}</version>

<scope>provided</scope>

</dependency>


-<dependency>

<groupId>org.apache.spark</groupId>

<artifactId>spark-sql_${scala.tools.version}</artifactId>

<version>${spark.version}</version>

<scope>provided</scope>

</dependency>


-<dependency>

<groupId>org.apache.spark</groupId>

<artifactId>spark-hive_${scala.tools.version}</artifactId>

<version>${spark.version}</version>

<scope>provided</scope>

</dependency>


-<dependency>

<groupId>org.apache.spark</groupId>

<artifactId>spark-catalyst_${scala.tools.version}</artifactId>

<version>${spark.version}</version>

<scope>provided</scope>

</dependency>


-<dependency>

<groupId>com.typesafe</groupId>

<artifactId>config</artifactId>

<version>1.3.1</version>

</dependency>


-<dependency>

<groupId>joda-time</groupId>

<artifactId>joda-time</artifactId>

<version>2.9.4</version>

</dependency>


-<dependency>

<groupId>commons-beanutils</groupId>

<artifactId>commons-beanutils</artifactId>

<version>1.9.2</version>

</dependency>


-<dependency>

<groupId>commons-codec</groupId>

<artifactId>commons-codec</artifactId>

<version>1.10</version>

</dependency>


-<dependency>

<groupId>oracle.jdbc.driver</groupId>

<artifactId>oraclethin</artifactId>

<version>11gr2</version>

</dependency>


-<dependency>

<groupId>org.jasypt</groupId>

<artifactId>jasypt</artifactId>

<version>${jasypt.version}</version>

</dependency>


-<dependency>

<groupId>org.jasypt</groupId>

<artifactId>jasypt-spring31</artifactId>

<version>${jasypt.version}</version>

</dependency>

</dependencies>


-<build>

<sourceDirectory>src/main/scala</sourceDirectory>


-<plugins>


-<plugin>

<groupId>net.alchim31.maven</groupId>

<artifactId>scala-maven-plugin</artifactId>

<version>3.2.2</version>


-<executions>


-<execution>


-<goals>

<goal>compile</goal>

<goal>testCompile</goal>

</goals>


-<configuration>


-<args>

<arg>-dependencyfile</arg>

<arg>${project.build.directory}/.scala_dependencies</arg>

</args>

</configuration>

</execution>

</executions>

</plugin>


-<plugin>

<groupId>org.codehaus.mojo</groupId>

<artifactId>exec-maven-plugin</artifactId>

<version>1.5.0</version>


-<configuration>

<mainClass>com.abc.pdr.member.PDRDriver</mainClass>

</configuration>

</plugin>


-<plugin>

<groupId>org.apache.maven.plugins</groupId>

<artifactId>maven-shade-plugin</artifactId>

<version>2.4.3</version>

<configuration> </configuration>


-<executions>


-<execution>

<phase>package</phase>


-<goals>

<goal>shade</goal>

</goals>


-<configuration>


-<relocations>


-<relocation>

<pattern>org.apache.commons.beanutils</pattern>

<shadedPattern>com.abc.member.etl.util</shadedPattern>

</relocation>

</relocations>


-<transformers>


-<transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">

<mainClass>com.abc.pdr.member.PDRDriver</mainClass>

</transformer>

</transformers>

</configuration>

</execution>

</executions>

</plugin>

</plugins>

</build>

</project>
