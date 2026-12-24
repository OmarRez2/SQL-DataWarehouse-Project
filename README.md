# SQL data warehouse project

A guided learning project: a SQL Server warehouse built in bronze, silver and gold layers. It is in progress. So far the repository holds the script that creates the database and its three schemas.

[Init script](Scripts/init_database.sql) · [Course](https://youtu.be/9GVqKuTVANE) · [License](LICENSE)

I am following the [SQL Data Warehouse from Scratch](https://youtu.be/9GVqKuTVANE) course by **Data With Baraa**. The design comes from the course. I am building it to learn how a warehouse is put together, from raw files to tables ready for analysis.

## Status

| Part | Status |
|---|---|
| `DataWarehouse` database and the `bronze`, `silver` and `gold` schemas | Done |
| CRM and ERP source CSV files in `Datasets/` | Next |
| Bronze layer: tables and load scripts | Next |
| Silver layer: cleaning and standardising | Next |
| Gold layer: model for analysis | Next |
| Quality checks in `Tests/` | Next |
| Data model documentation in `Docs/` | Next |
| SQL analysis of customers, products and sales trends | Next |

## The plan

```mermaid
flowchart LR
    A["CRM CSV files<br/>(planned)"] --> C["bronze<br/>schema created, loading planned"]
    B["ERP CSV files<br/>(planned)"] --> C
    C --> D["silver<br/>schema created, cleaning planned"]
    D --> E["gold<br/>schema created, model planned"]
    E --> F["SQL analysis<br/>(planned)"]
```

| Layer | What it will do |
|---|---|
| Bronze | Keep the data as it arrives from the CSV files. |
| Silver | Clean it, fix quality problems and standardise it. |
| Gold | Combine both sources into one model for analytical queries. |

The scope is the latest data only. Keeping history is not part of the plan.

## Run the init script

> **Warning:** `init_database.sql` drops any existing database named `DataWarehouse`. It disconnects other users, rolls back their open transactions and permanently deletes all data in it. Back up anything you need first, and check which server you are connected to.

You need SQL Server and permission to create databases.

1. Open [`Scripts/init_database.sql`](Scripts/init_database.sql) in SQL Server Management Studio.
2. Run the whole script.
3. Check that `DataWarehouse` now has the `bronze`, `silver` and `gold` schemas. There are no tables yet.

## Files

| Path | What it is |
|---|---|
| [`Datasets/`](Datasets/) | Placeholder only for now, for the source files |
| [`Docs/`](Docs/) | Placeholder only for now, for the data model |
| [`Scripts/`](Scripts/) | `init_database.sql`, which creates the database and schemas. Layer scripts will go here |
| [`Tests/`](Tests/) | Placeholder only for now, for quality checks |
| [`LICENSE`](LICENSE) | MIT License |

## Finished warehouse work

For a finished warehouse, see [Wide World Importers supply chain analytics](https://github.com/OmarRez2/wide-world-importers-supply-chain-analytics), our DEPI graduation project.

## License

[MIT License](LICENSE).

---

Built by [Omar Rezk](https://omarrez2.github.io) · [LinkedIn](https://www.linkedin.com/in/omar-rezk-70868b211/) · [More projects](https://omarrez2.github.io/projects/)
