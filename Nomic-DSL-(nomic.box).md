In this section you will find informations how to write `nomic.box` descriptor script. The descriptor script is simple text file.We're using groovy as main language here and we created declarative DSL.In descriptor script, the smallest item is called Fact. Each fact fan be installed and reverted. The minimum descriptor script contains 3 required facts: the box name, the box group and version. 

```groovy
group = "app"
name = "some-box"
version = "1.0.0"
```

In your descriptor scripts, you can also use some useful global variables:

* **group** box group can be any string. You can also structure groups with `/` character.
* **name** is box name that must be unique because it's used for identification
* **version** box version
* **user** username the nomic is using for installation/uploading files into HDFS configured in `nomic.conf`
* **homeDir** each used in HDFS might have his own home directory. It's usefull when you want to sandboxing your applications/analyses.
* **appDir** path to application directory in HDFS where are applications installed. The default value is ${homeDir}/app.
* **defaultSchema** contain default HIVE schema that is configure via `nomic.conf`. Also good if you want to sandboxing your apps.

