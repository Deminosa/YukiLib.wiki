# Example
```java
Table table = new Table("user");
Colum colums = new Colum();
		
colums.create("UUID", ColumType.UUID);
colums.create("pos", ColumType.VARCHAR_16);
		
table.create(colums);
		
ColumValue pos = new ColumValue("pos", User.get(player).getLocation().toString());
ColumValue uuid = new ColumValue("uuid", player.getUniqueId().toString());

table.setFirstColum(uuid);
		
table.updateColum(new Update(new Search("UUID", player.getUniqueId().toString()), pos));
```

# Table
MySQL has simplified. The connection can be set in the config. The table parameter is basically the complete table. Say By creating the class "Table" you have created a whole table. To add rows to the "Table" you need to use the "Colum" class. After you create a variable for it, you can create rows with your variable. Then you create the table. For example:

```java
Table table = new Table("user");
Colum colums = new Colum();

columns.create("UUID", ColumType.UUID);
columns.create("pos", ColumType.VARCHAR_16);
table.create(colums);
```

## ColumValue ___(Explanation)___
To put it simply, a "CloumValue" is just a key and value. The Key can't be changed after create this, but the value can be.

## Update ___(Explanation)___

## Search ___(Explanation)___

## Get a Value

## 