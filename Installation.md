WIP...

There is no installation procedure yet, however here is a way to be up and running quite fast.

- Download the source code from Git as a ZIP file and unzip it into your server root or project directory.
- create a database with the name of your choice.
- Use zogg-init.sql from the install folder to create the Tables in this data base.
- Use Zogg-data to initialise standard values.
- Look to sk_configuration table and modify appropriately the values inside.
- Copy db-settings_distrib.php from the install folder to db-settings.php and save it in the models folder.
- Edit db-settings.php and set the host name, data base name, user name and password for your MySQL server.
- Open the directory where you installed ZOGG in your browser, you can login with user: admin and password topsecret