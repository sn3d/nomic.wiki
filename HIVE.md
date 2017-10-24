You can declare in descriptor also facts for HIVE. You can declare tables, schemes, you can also ensure the Hive 
scripts executions. Everything for Hive must be wrapped in `hive` section. 

## Table fact

Following example show how to create simple table in default schema you have configured in `nomic.conf`:

```groovy
group = "app"
name = "some-box"
version = "1.0.0"

hive {
    table 'authors' from "create_authors_table.q"
}
```

In you box, you need to have the hive qurey file `create_authors_table.q` that will create table if it's not present in
system:

```sql
CREATE EXTERNAL TABLE authors(
  NAME STRING,
  SURNAME STRING
)
STORED AS PARQUET
LOCATION '/data/authors';
``` 

### Placeholders in scripts

In your hive scripts you can use placeholders they will be replaced with values from descriptor. Values are declared via
`fields`. This is sometime usefull when you want e.g. place table into some schema.

```groovy
hive {
    fields 'APP_DATA_DIR': "${appDir}/data", 'DATABASE_SCHEMA': defaultSchema
    
    table 'authors' from "create_authors_table.q"
}  
```

The `create_authors_table.q` then use these placeholders:

```sql
CREATE EXTERNAL TABLE ${DATABASE_SCHEMA}.authors(
  NAME STRING,
  SURNAME STRING
)
STORED AS PARQUET
LOCATION '${APP_DATA_DIR}/authors';
```

## Schema fact

This fact create schema during installation and drop this schema during uninstall procedure. This fact is useful if you want to declare multiple schemas or if you don't want to rely on default schema. 

```groovy
hive {
   schema 'my_schema'
}
```

As I mentioned the example above will drop the schema during uninstall process that means also during upgrading. If you want to prevent this, you can mark schema with `keepIt`.

```groovy
hive {
   schema 'my_schema' keepIt true
}
```

### Default schema

You can also declare schemas in `hive` block. In this case, the schema will be used as default schema across all facts inside hive block.

Also you might have multiple blocks. The example below demonstrate more complex usage of schemas.

```groovy
hive("${user}_${name}_staging") {
    table 'some_table' from 'some_script.q'
}

hive("${user}_${name}_processing") {
    fields 'DATABASE_SCHEMA': "${user}_${name}_processing"  
    table 'some_table' from 'some_script.q'
}

hive("${user}_${name}_archive") {
    table 'some_table' from 'some_script.q'
}
```
This descriptor script will ensure 3 schemas where name of schema will be created as composition of user name, box name and some postfix. As you can see, each section might have own `fields` declaration.

