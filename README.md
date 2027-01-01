# Lakehouse Data Pipelines with Spark and dbt

A local data engineering learning project. dbt transforms data inside PostgreSQL, which runs in Docker.

**Current state:** the database and the dbt connection work, and the model folders are ready. There are no models yet. PySpark and Airflow are planned and not set up.

## Architecture

![Planned pipeline: Airflow loads CSV and JSON files into PostgreSQL, then runs and tests dbt models](docs/architecture.png)

*Target architecture. PostgreSQL and the dbt project are set up today. Airflow and the `dags/` folder are planned. The dbt profile is stored in the home folder at `~/.dbt/profiles.yml`, not inside this project.*

## Stack

- PostgreSQL 16 (Docker Compose)
- dbt Core 1.12.8 with dbt-postgres 1.11.0
- Python 3.14

## Structure

```
compose.yaml          PostgreSQL container
requirements.txt      Python packages
lakehouse_dbt/        dbt project
  models/staging/       one model per source table: rename, cast, clean
  models/intermediate/  joins and business logic
  models/marts/         final tables for reporting
  macros/  seeds/  tests/
scripts/              helper scripts
data/                 local data files (not in Git)
docs/                 project notes
```

## Setup

1. Copy `.env.example` to `.env` and set a password.
2. Start the database:

   ```bash
   docker compose up -d
   ```

3. Install the Python packages:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

4. Add a `lakehouse_dbt` profile to `~/.dbt/profiles.yml`. Use host `localhost`, port `5433`, user `dbt_user`, database `analytics`, schema `analytics`, and the password from `.env`.
5. Test the connection from inside the dbt project folder:

   ```bash
   cd lakehouse_dbt
   dbt debug
   ```

## Good to know

- Run dbt from `lakehouse_dbt/`. From the top folder, dbt can't find `dbt_project.yml`.
- PostgreSQL only reads the password from `.env` when it creates the database for the first time. Changing `.env` later doesn't change the password of an existing database.
- Docker Compose names the data volume after the top folder, so renaming that folder starts a new, empty database.
