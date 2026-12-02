# Class Notes

## Database Basics

<details>
<summary>What is a database?</summary>

- A server for managing data.
- Can store, retrieve, delete and update data

</details>

<details>
<summary>What are some applications of databases?</summary>

- Stores - Track inventory
- Banks - Transactions
- Streaming - YouTube, Netflix, etc... (Metadata)?

</details>

<details>
<summary>What is metadata?</summary>

- Data about data
- Title, author, date, uploaded etc...

</details>

<details>
<summary>Parts of a table</summary>

What are the following?

- Column (Attribute / Field)
- Row (Tuple / Instance)
- Primary Key - Has to be unique!
- Foreign Key - References primary key on another table

**Pokemons**

| PokeID |  Pokemon   | TypeID |
| :----: | :--------: | :----: |
|   1    |  Pikachu   |   1    |
|   2    |  Squirtle  |   2    |
|   3    | Charmander |   3    |
|   4    | Bulbasaur  |   4    |

**Types**

| TypeID |   Type    |
| :----: | :-------: |
|   1    | lightning |
|   2    |   water   |
|   3    |   fire    |
|   4    |   grass   |

</details>

<details>
<summary>Common SQL Words</summary>

1. SELECT

- Which COLUMNS to include in output table
- Ex: SELECT columnName
- Ex: SELECT columnName1, columnName2, columnName3

2. FROM

- Which TABLE to pull data from
- Ex: SELECT columnName FROM tableName

3. JOIN

- Another TABLE to glue / concatenate to the output
- Ex: SELECT columnName FROM tableName1 JOIN tableName2

4. ON

- What COLUMNS must match when joining two tables
- Ex: SELECT columnName FROM tableName1 JOIN tableName2 ON tableName1.columnName = tableName2.columnName

5. WHERE - Which ROWS to include in the output table

- Ex: SELECT columnName FROM tableName WHERE columnName = value
- Ex: SELECT columnName FROM tableName WHERE columnName like '%letter%' (use this one when filtering by a letter. Value should contain given letter)

6. ; - Always end an sql query with a semicolon.

</details>

## SQL Practice

<details>
<summary>I want a list of all the Pokemons I have collected</summary>

SELECT Pokemon FROM Pokemons;

</details>

<details>
<summary>I want a list of all the types of Pokemon I can collect</summary>

SELECT Type FROM Types;

</details>

<details>
<summary>I want a list of all the Pokemon Types and the ID's for each type </summary>

SELECT TypeID, Type FROM Types;

</details>

<details>
<summary>I want a list of all my Pokemon and their ID Numbers!</summary>

SELECT PokeID, Pokemon FROM Pokemons;

</details>

<details>
<summary>I want a list of all my Pokemon and their IDs that are of water type</summary>

SELECT PokeID, Pokemon FROM Pokemons

WHERE TypeID = 2;

</details>

<details>
<summary>I want a list of all my Pokemon and their IDs that are of fire type</summary>

SELECT PokeID, Pokemon FROM Pokemons

WHERE TypeID = 3;

</details>

<details>
<summary>I want a list of all pokemon attributes where the type is water and the pokemon name has an “s” in it.</summary>

SELECT \* FROM Pokemons

WHERE TypeID = 2 AND name like '%s%';

</details>

<details>
<summary>I want a list of all pokemon attributes where the type is lightning or the pokemon name has a “k” in it.</summary>

SELECT \* FROM Pokemons

WHERE TypeID = 1 OR name like '%k%';

</details>
