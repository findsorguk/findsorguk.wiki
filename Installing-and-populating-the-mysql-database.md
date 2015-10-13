After installing the source code, you now need to install and populate the MySQL database. Let's assume you have phpmyadmin installed and now follow these steps:

1. Create your database with utf8-unicode-ci as the collation to ensure all the character sets work properly. 
2. Within the source code folder for the project you will find a folder labelled SQL. You will need to import the file named database.sql. This creates the structure for the database.

    mysql -u username -p databasename < database.sql

3. After running this, you will need to import the dropdown structure and lookup tables for the project. So you now need to import the file labelled populateTables.sql. This is quite large, so you may need to do this via the command line interface. 

For example:

    mysql -u username -p databasename < populateTables.sql

If these commands run successfully, you will now have the database structure. You now need to configure the variables for the site to run.