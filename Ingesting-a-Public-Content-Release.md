 Prerequisites: 
  - Postgres 9.2+
  - Public Content Release tar
     - provided on the releases
  - basic command line capabilities



1. untar the Public Content Release

  ```
  tar xzvf YYYY-MM-DD_GCIS_vX.Y.Z_database.tar.gz
  x YYYY-MM-DD_GCIS_vX.Y.Z_database_contents.dump
  x YYYY-MM-DD_GCIS_vX.Y.Z_database_schema.dump
  ```

2. create the user 'gcisops'*

  `$ createuser -s -r -d gcisops`  

 
3. create the database 'gcis', load the schema, set your audit variables, load the content

  ```
  # CREATE DATABASE gcis OWNER gcisops;
  # \i YYYY-MM-DD_GCIS_vX.Y.Z_database_schema.dump
  # SET SESSION audit.username = 'YOUR_NAME';
  # SET SESSION audit.note = 'Ingest from Public Content Release vVERSION';
  # \i YYYY-MM-DD_GCIS_vX.Y.Z_database_contents.dump
  ```
 

***

\* If you would like to use a different user than 'gcisops', use that name instead & replace all instances of 'gcisops' with your preferred username in the two SQL dumps.