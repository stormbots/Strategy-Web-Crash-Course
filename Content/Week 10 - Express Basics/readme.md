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

| TypeID |   Type   |
| :----: | :------: |
|   1    | electric |
|   2    |  water   |
|   3    |   fire   |
|   4    |  grass   |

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

WHERE TypeID = 2 AND Pokemon like '%s%';

</details>

<details>
<summary>I want a list of all pokemon attributes where the type is lightning or the pokemon name has a “k” in it.</summary>

SELECT \* FROM Pokemons

WHERE TypeID = 1 OR Pokemon like '%k%';

</details>

## Express Setup

- Install necessary packages `npm install express pg helmet cors express-rate-limit morgan nodemon dotenv`
- Add the following to your package.json file
  ```json
  "scripts": {
      "start-dev": "nodemon index.js",
      "start": "node index.js",
      "seed-dev": "nodemon ./db/seed.js",
      "seed": "node ./db/seed.js"
  },
  ```
- create the following files and folders
  - api
    - index.js
    - tableName.js
  - db
    - index.js
    - tableName.js
    - client.js
    - seed.js
  - index.js
- Setup your main index.js

  ```js
  require("dotenv").config();

  const express = require("express");
  const helmet = require("helmet");
  const cors = require("cors");
  const rateLimit = require("express-rate-limit");
  const morgan = require("morgan");
  const apiRouter = require("./api");

  const app = express();
  const PORT = process.env.PORT || 3000;

  app.set("trust proxy", 1);

  app.use(helmet());
  app.use(cors({ origin: process.env.FRONTEND_URL || "*" }));
  app.use(morgan(process.env.NODE_ENV === "production" ? "combined" : "dev"));
  app.use(rateLimit({ windowMs: 15 * 60 * 1000, limit: 100 }));
  app.use(express.json({ limit: "100kb" }));

  app.use("/api", apiRouter);

  app.use((req, res) => {
    res.status(404).json({ error: "Route not found" });
  });

  app.use((err, req, res, next) => {
    console.error(err);
    res.status(500).json({ error: "Internal Server Error" });
  });

  app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
  });
  ```

- create a database for your project
  - go into postgres `psql`
  - create a database `create database database_name;`
  - quit postgres `\q`

- Setup your client

  ```js
  const { Pool } = require("pg");

  const connectionString = process.env.DATABASE_URL || "postgresql://%2Fvar%2Frun%2Fpostgresql/database_name";

  const client = new Pool({
    connectionString,
    ssl: process.env.NODE_ENV === "production" ? { rejectUnauthorized: false } : false,
  });

  module.exports = client;
  ```

- Setup your seed file (this is an example for a table named categories)

  ```js
  require("dotenv").config();

  const client = require("./client");
  const db = require("./index");

  async function dropTables() {
    await client.query(`
        DROP TABLE IF EXISTS categories;
    `);
  }

  async function createTables() {
    await client.query(`
        CREATE TABLE categories (
        id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        name VARCHAR(50) UNIQUE NOT NULL
        );
    `);
  }

  async function seedData() {
    const pizza = await db.createCategory("pizza");
    const sides = await db.createCategory("sides");
    const drinks = await db.createCategory("drinks");
  }

  async function rebuildDB() {
    try {
      console.log("Dropping existing tables...");
      await dropTables();

      console.log("Creating tables...");
      await createTables();

      console.log("Seeding data...");
      await seedData();

      console.log("Database seeded successfully.");
    } catch (err) {
      console.error("Error seeding database:", err);
    } finally {
      await client.end();
    }
  }

  rebuildDB();
  ```

- Create dedicated files for sql queries for each table (this is continuing the categories example from before)

  ```js
  const client = require("./client");

  async function createCategory(name) {
    const {
      rows: [category],
    } = await client.query(
      `INSERT INTO categories (name)
      VALUES ($1)
      RETURNING *;`,
      [name],
    );
    return category;
  }

  async function getAllCategories() {
    const { rows } = await client.query("SELECT * FROM categories ORDER BY name;");
    return rows;
  }

  async function getCategoryById(id) {
    const {
      rows: [category],
    } = await client.query("SELECT * FROM categories WHERE id = $1;", [id]);
    return category;
  }

  async function updateCategory(id, name) {
    const {
      rows: [category],
    } = await client.query(
      `UPDATE categories
      SET name = $1
      WHERE id = $2
      RETURNING *;`,
      [name, id],
    );
    return category;
  }

  async function deleteCategory(id) {
    const {
      rows: [category],
    } = await client.query("DELETE FROM categories WHERE id = $1 RETURNING *;", [id]);
    return category;
  }

  module.exports = {
    createCategory,
    getAllCategories,
    getCategoryById,
    updateCategory,
    deleteCategory,
  };
  ```

- Setup your exports in the your db folder's index file (this is continuing the categories example from before)
  ```js
  module.exports = {
    ...require("./categories"),
  };
  ```
- Setup your exports in your api folder's index file (this is continuing the categories example from before)

  ```js
  const express = require("express");
  const router = express.Router();

  const categoriesRouter = require("./categories");

  router.use("/categories", categoriesRouter);

  module.exports = router;
  ```

- Setup your routes in each dedicated table file in your api folder (this is continuing the categories example from before)

  ```js
  const express = require("express");
  const router = express.Router();
  const db = require("../db");

  // GET /api/categories
  router.get("/", async (req, res, next) => {
    try {
      const categories = await db.getAllCategories();
      res.json(categories);
    } catch (err) {
      next(err);
    }
  });

  // GET /api/categories/:id
  router.get("/:id", async (req, res, next) => {
    try {
      const category = await db.getCategoryById(req.params.id);
      if (!category) {
        return res.status(404).json({ error: "Category not found" });
      }
      res.json(category);
    } catch (err) {
      next(err);
    }
  });

  // POST /api/categories
  router.post("/", async (req, res, next) => {
    try {
      const { name } = req.body;
      if (!name) {
        return res.status(400).json({ error: "Category name is required" });
      }

      const newCategory = await db.createCategory(name);
      res.status(201).json(newCategory);
    } catch (err) {
      next(err);
    }
  });

  // PATCH /api/categories/:id
  router.patch("/:id", async (req, res, next) => {
    try {
      const { name } = req.body;
      if (!name) {
        return res.status(400).json({ error: "Category name is required" });
      }

      const updatedCategory = await db.updateCategory(req.params.id, name);
      if (!updatedCategory) {
        return res.status(404).json({ error: "Category not found" });
      }
      res.json(updatedCategory);
    } catch (err) {
      next(err);
    }
  });

  // DELETE /api/categories/:id
  router.delete("/:id", async (req, res, next) => {
    try {
      const deletedCategory = await db.deleteCategory(req.params.id);
      if (!deletedCategory) {
        return res.status(404).json({ error: "Category not found" });
      }
      res.json({ deleted: deletedCategory });
    } catch (err) {
      next(err);
    }
  });

  module.exports = router;
  ```
