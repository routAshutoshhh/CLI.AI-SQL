This Project is for creating a cli which can be installed by anyone which can be used to generate the MySql commands according to the tables and relationships present in between the tables .

## 🎯 Goal

Build a **CLI tool** that allows users to query a MySQL database using **natural language**.

The tool automatically:

1. Reads the database schema (tables, columns, foreign keys).
2. Sends schema + user request to an **AI model**.
3. Gets back a SQL query.
4. Executes query and displays results in a pretty CLI table.
