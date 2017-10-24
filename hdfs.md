# HDFS Facts
In `hdfs` section you can declare facts they're operating with HDFS.

## Resource fact
The `resource` fact is declaring which resource from your box will be uploaded 
to where in HDFS. Let's imagine we've got box archive like:

    /nomic.box
    /some-file.xml

The descriptor below will install the `some-file.xml` into application's folder (depends how it's configured).

```groovy
group = "app"
name = "some-box"
version = "1.0.0"

hdfs {
    resource 'some-file.xml'
}
```

With small modification you can place any resource to any path. E.g. following example will demonstrate how to
place some file to root `/app`.

```groovy
hdfs {
    resource 'some-file.xml' to '/app/workflow.xml'
}
```

If you dont' place `/` character, the file will be paced into working directory that is basically `${appDir}`.


```groovy
hdfs {
    resource 'some-file.xml' to 'workflows/some-workflow.xml'
}
```
The example above will ensure the file in `${appDir}/workflows/some-workflow.xml` where the `some-file.xml` content 
will be copied.

Also you can redefine the default working directory:
```groovy
hdfs("/path/to/app") {
    resource 'some-file.xml'
}
```
This example above will install `some-file.xml` into `/path/to/app/some-file.xml`

As I mentioned, the facts are can be installed and uninstalled. In the `resource` case, uninstall means the file
will be removed. Anyway you can mark file by setting property `keepIt` to `true` and uninstall will keep the file:
```groovy
hdfs("/path/to/app") {
    resource 'some-file.xml' keepIt true
}
```

## Dir fact

You can also declare presence of directory via `dir` fact. The declaration will create empty new directory if is not present yet.

```groovy
hdfs {
    dir "data"
}
```

Because path start without `/` character, the directory will be created in current working directory. This declaration
also ensure uninstalling that means the folder will be removed when uninstall or upgrade. If you wish to keep it, you 
can use the `keepIt` parameter:

```groovy
hdfs {
    dir "data" keepIt true
}
```