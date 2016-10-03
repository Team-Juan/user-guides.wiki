## SQL Brief:

SQL is a programming language that stands for **S**tructured **Q**uery **L**anguage. Some folks pronounce it "ess-que-el" and some others pronounce it "sequel." It is a very powerful language that allows you to manipulate and retrieve data in a database. 

## SQL Use:

SQL is used worldwide as a database management language. It is the standard language that nearly everyone uses when manipulating databases. In order to use SQL, you must issue query statement commands to the database. One such example of an SQL statement:

`/* This is a comment. You can provide simple notes in comment blocks. *\  `

`SELECT sID, fName, lName FROM Students WHERE lName LIKE 'A%';`  `

`/* This SQL statement will be explained below. *\`


## Retrieving data from a database:

Retrieving data from a database is a simple task, that can evolve into a very complicated looking statement. To continue the example from above. Let's walk through each part of it.

`SELECT - Is the command you use to retrieve data (rows) from the database.`
  
`sID, fName, lName - These are column names from the database.  `

`FROM Students - This is the name of the table you are retrieving data from.  `

`WHERE lName LIKE 'A%'- This is a conditional operator that allows you to specify specific conditions to meet with the data. In this instance, we will only retrieve rows from the table where the student's last name begins with an 'A'.`

`; - This is the conclusion to your statement. This tells SQL to run all the proceeding code, without it, it will not execute! `