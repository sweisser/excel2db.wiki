Welcome to the excel2db wiki!

excel2db allows you to quickly import excel data into JDBC databases.

All you have to do is to structure your excel data like this:

[[https://github.com/sweisser/excel2db/blob/master/src/main/resources/excel2db_example_screenshot.png|alt=excel2db_example_screenshot.png]]

When you got the excel prepared, just call excel2db with the database parameters:

`java -jar excel2db.jar <excelfile> <jdbcUrl> <jdbcUser> <jdbcPassword> <jdbcDriverClass>`

**Example using H2 Database**

`java -jar excel2db.jar data.xlsx jdbc:sqlite:D:\\testdb.db user pwd org.sqlite.JDBC`

**Example using Oracle Database**

`java -jar excel2db.jar data.xlsx jdbc:h2:data user pwd oracle.jdbc.driver.OracleDriver`

