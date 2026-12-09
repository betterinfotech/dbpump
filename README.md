# DBPump

**High-performance cross-platform database migration and data portability engine.**

Designed and developed by **Shane Wilson | Better Info Tech**

![Version](https://img.shields.io/badge/version-0.2.0-blue)
![Python](https://img.shields.io/badge/Python-3.14-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)
![Tests](https://img.shields.io/badge/tests-23%20passed-brightgreen)
![License](https://img.shields.io/badge/license-proprietary-orange)

## Overview

DBPump is a high-performance database migration engine designed
for high-volume data movement, database export, restore and
cross-platform migration.

DBPump combines native database bulk-loading technologies
with a unified, database-independent interface, enabling
high-performance data movement between different database
platforms.

DBPump uses Apache Arrow, ADBC, Apache Parquet and Zstandard
compression to deliver high-throughput data transfer with
bounded memory consumption.

Available as both a standalone command-line utility and an
embeddable Python library, DBPump can be integrated directly
into applications, automation scripts, ETL workflows and
data engineering pipelines.

## Performance Highlights

- Up to **1.88 million rows per second** export throughput.
- Up to **1.51 million rows per second** import throughput
  in public-wheel acceptance testing.
- **100 million records** exported in under 69 seconds.
- **14.6x compression** using Parquet and Zstandard.
- Only **160 MB peak memory** when exporting 100 million
  records from a 7.44 GB database.
- All four supported migration paths tested with
  10 million records.

## Supported Database Platforms

| Database | Status |
|---|---|
| SQLite | Available |
| PostgreSQL | Available |
| Microsoft SQL Server | Planned |
| Oracle Database | Planned |
| MySQL | Planned |

## Migration Compatibility

| Source / Target | SQLite | PostgreSQL |
|---|---|---|
| SQLite | Supported | Supported |
| PostgreSQL | Supported | Supported |

## Features

- High-performance database export and import.
- Cross-database migration.
- Native database bulk operations.
- Apache Arrow record batch processing.
- Compressed Apache Parquet storage.
- Portable database dump format.
- Automatic basic schema and datatype conversion.
- Primary key preservation.
- Bounded memory consumption.
- Live progress reporting.
- Standalone command-line interface.
- Simplified public Python API.
- Automatic database connection management.
- Selective table export through the Python API.
- Programmable progress callbacks.
- Compiled proprietary implementation.
- Automated unit and integration testing.

## Architecture

```mermaid
flowchart TD
    CLI[Command-Line Interface] --> API[Public Python API]
    APP[Python Applications] --> API
    API --> ENGINE[DBPump Migration Engine]
    ENGINE --> ADAPTERS[Database Adapters]
    ADAPTERS --> SQLITE[(SQLite)]
    ADAPTERS --> PG[(PostgreSQL)]
    ENGINE <--> DUMP[Portable DBPump Dump]
```

### Data Movement

```mermaid
flowchart LR
    A[Source Database] --> B[Database Adapter]
    B --> C[Apache Arrow]
    C --> D[DBPump Dump]
    D --> E[Apache Arrow]
    E --> F[Database Adapter]
    F --> G[Target Database]
```

DBPump separates database-specific operations from its
core migration engine through an extensible adapter architecture.

The command-line interface and public Python API share
the same underlying migration implementation.

A portable `.pump` directory contains:

- Migration manifest.
- Table metadata.
- Compressed Parquet data files.

## Installation

### System Requirements

- Windows 10 or Windows 11 (64-bit).
- Python 3.14 (64-bit).
- Internet connection for initial dependency installation.

DBPump is distributed as a compiled Python wheel (.whl).
No source code compilation is required.

### Option 1: Install the Command-Line Utility (Recommended)

Using uv:

```powershell
uv tool install --python 3.14 https://github.com/betterinfotech/dbpump/releases/download/v0.2.0/dbpump-0.2.0-cp314-cp314-win_amd64.whl
```

If DBPump is already installed using uv:

```powershell
uv tool install --upgrade --python 3.14 https://github.com/betterinfotech/dbpump/releases/download/v0.2.0/dbpump-0.2.0-cp314-cp314-win_amd64.whl
```

If you do not have uv installed, see the
[uv installation guide](https://docs.astral.sh/uv/getting-started/installation/).

### Option 2: Install as a Python Library

From within an existing Python 3.14 project:

```powershell
uv add https://github.com/betterinfotech/dbpump/releases/download/v0.2.0/dbpump-0.2.0-cp314-cp314-win_amd64.whl
```

DBPump can then be imported directly into your application:

```python
import dbpump
```

The standalone uv tool installation is isolated from your
project's Python environment. Install DBPump as a project
dependency when using the Python API.

### Option 3: Download and Install Using pip

1. Visit the [DBPump Releases](https://github.com/betterinfotech/dbpump/releases) page.
2. Download `dbpump-0.2.0-cp314-cp314-win_amd64.whl`.
3. Open PowerShell.
4. Run:

```powershell
cd "$HOME\Downloads"

py -3.14 -m pip install .\dbpump-0.2.0-cp314-cp314-win_amd64.whl
```

## Getting Started

Verify the installation:

```powershell
dbpump info
```

Display supported databases:

```powershell
dbpump drivers
```

Display available commands:

```powershell
dbpump --help
```

Display export and import options:

```powershell
dbpump export --help
dbpump import --help
```

## Python API

Introduced in v0.2.0, the public Python API provides a
simplified interface for database export and restore.

DBPump automatically handles adapter selection, database
connections, migration execution and resource cleanup.

### Export a Database

```python
import dbpump

manifest = dbpump.export(
    source="sqlite",
    database="employees.db",
    output="demo.pump",
)

print(f"Exported {manifest.total_rows:,} records")
```

### Restore a Database

```python
import dbpump

rows = dbpump.restore(
    target="sqlite",
    database="restored.db",
    source="demo.pump",
    trust_source_ddl=True,
)

print(f"Restored {rows:,} records")
```

Only enable `trust_source_ddl` when restoring trusted dumps.

### Cross-Database Migration

Export from SQLite and restore into PostgreSQL:

```python
import dbpump

dbpump.export(
    source="sqlite",
    database="employees.db",
    output="migration.pump",
)

rows = dbpump.restore(
    target="postgresql",
    host="127.0.0.1",
    port=5432,
    database="targetdb",
    username="postgres",
    schema="public",
    source="migration.pump",
)

print(f"Migrated {rows:,} records")
```

The PostgreSQL password can be supplied through the
`DBPUMP_PASSWORD` environment variable or the optional
`password` argument.

The Python API does not prompt interactively for passwords.

### Selective Table Export

Export only the required tables:

```python
import dbpump

manifest = dbpump.export(
    source="sqlite",
    database="company.db",
    output="selected_tables.pump",
    tables=["employees", "departments"],
)

print(f"Exported {manifest.total_rows:,} records")
```

### Progress Callbacks

Integrate migration progress into your own applications:

```python
import dbpump

total_rows = 0

def report_progress(rows):
    global total_rows
    total_rows += rows
    print(f"Processed {total_rows:,} records")

dbpump.export(
    source="sqlite",
    database="employees.db",
    output="progress_demo.pump",
    progress=report_progress,
)
```

Progress callbacks receive incremental row counts and
can be used with both export and restore operations.

Progress represents processed rows, not necessarily
committed database transactions.

### Public API Reference

#### dbpump.export()

| Parameter | Description |
|---|---|
| source | Source database platform |
| database | Database name or SQLite file path |
| output | Output dump directory |
| host | Database server hostname |
| port | Database server port |
| username | Database username |
| password | Optional database password |
| schema | PostgreSQL schema |
| tables | Optional list of tables to export |
| progress | Optional progress callback |

Returns a dump manifest containing table metadata and
exported row counts.

#### dbpump.restore()

| Parameter | Description |
|---|---|
| target | Target database platform |
| database | Database name or SQLite file path |
| source | Source dump directory |
| host | Database server hostname |
| port | Database server port |
| username | Database username |
| password | Optional database password |
| schema | PostgreSQL schema |
| trust_source_ddl | Allow trusted SQLite source DDL |
| progress | Optional progress callback |

Returns the number of imported records.

## Quick Start Demo

Try DBPump with one million records without requiring
an external database server.

Run this demonstration in a new working directory.

### Step 1: Create a Sample Database

Save the following as `create_sample.py`:

```python
import sqlite3

with sqlite3.connect("employees.db") as conn:
    conn.execute("""
        CREATE TABLE employees (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            department TEXT,
            salary INTEGER
        )
    """)

    conn.executemany(
        "INSERT INTO employees VALUES (?, ?, ?, ?)",
        (
            (
                i,
                f"Employee {i}",
                "Engineering",
                50000 + i % 80000
            )
            for i in range(1, 1_000_001)
        ),
    )

print("Created database with 1,000,000 records.")
```

Run:

```powershell
uv run --no-project --python 3.14 create_sample.py
```

### Step 2: Export the Database

```powershell
dbpump export --source sqlite --database employees.db --output demo.pump
```

### Step 3: Restore the Database

```powershell
dbpump import --target sqlite --database restored.db --input demo.pump --trust-source-ddl
```

### Step 4: Verify the Results

```powershell
uv run --no-project --python 3.14 python -c "import sqlite3; print(sqlite3.connect('file:restored.db?mode=ro', uri=True).execute('SELECT COUNT(*), MIN(id), MAX(id), SUM(salary) FROM employees').fetchone())"
```

Expected result:

```text
(1000000, 1, 1000000, 89199540000)
```

You have successfully exported and restored one million records.

## Cross-Database CLI Migration Examples

### SQLite to SQLite

```powershell
dbpump export --source sqlite --database employees.db --output sqlite.pump

dbpump import --target sqlite --database restored_sqlite.db --input sqlite.pump --trust-source-ddl
```

### SQLite to PostgreSQL

```powershell
dbpump export --source sqlite --database employees.db --output sqlite_pg.pump

dbpump import --target postgresql --host 127.0.0.1 --database targetdb --username postgres --input sqlite_pg.pump
```

### PostgreSQL to SQLite

```powershell
dbpump export --source postgresql --host 127.0.0.1 --database sourcedb --username postgres --output pg_sqlite.pump

dbpump import --target sqlite --database restored_pg.db --input pg_sqlite.pump
```

### PostgreSQL to PostgreSQL

```powershell
dbpump export --source postgresql --host 127.0.0.1 --database sourcedb --username postgres --output pg_pg.pump

dbpump import --target postgresql --host 127.0.0.1 --database targetdb --username postgres --input pg_pg.pump
```

## Configuration and Usage Notes

- PostgreSQL target databases and schemas must already exist.
- PostgreSQL defaults to host 127.0.0.1, port 5432
  and schema public.
- Use `--schema` to specify an alternative PostgreSQL schema
  when using the CLI.
- The CLI requests PostgreSQL passwords interactively
  when required.
- Passwords can also be supplied using the
  `DBPUMP_PASSWORD` environment variable.
- The Python API accepts an optional `password` argument
  and does not prompt interactively.
- Target tables must not already exist.
- SQLite target database files must not already exist.
- Export directories must not already exist.
- Only enable source DDL execution with trusted dump files.
- Run each demonstration with fresh output paths and
  target tables.

## Performance Benchmarks

### Public Distribution - One Million Records

| Operation | Rows per second | Duration |
|---|---:|---:|
| SQLite export | 1,881,807 | 0.531 sec |
| SQLite restore | 1,513,280 | 0.661 sec |

Measured using the publicly distributed v0.1.0
compiled binary wheel.

### Import Performance - 10 Million Records

| Migration | Rows per second | Duration |
|---|---:|---:|
| SQLite to SQLite | 1,494,439 | 6.69 sec |
| SQLite to PostgreSQL | 1,048,984 | 9.53 sec |
| PostgreSQL to SQLite | 1,499,237 | 6.67 sec |
| PostgreSQL to PostgreSQL | 715,001 | 13.99 sec |

### Large-Scale Export - 100 Million Records

| Metric | Result |
|---|---:|
| Records exported | 100,000,000 |
| Export duration | 68.87 seconds |
| Export throughput | 1,452,028 rows/sec |
| Original database size | 7.44 GB |
| Compressed Parquet size | 509 MB |
| Compression ratio | 14.6x |
| Baseline memory | 49 MB |
| Peak memory | 160 MB |
| Additional peak memory | 111 MB |

### v0.2.0 Compiled Distribution Validation

| Operation | Records | Rows per second | Duration |
|---|---:|---:|---:|
| PostgreSQL export | 1,000,000 | 688,344 | 1.453 sec |
| SQLite restore | 1,000,000 | 1,332,605 | 0.750 sec |

Benchmarks were conducted on a local development machine
using synthetic datasets.

Import throughput excludes export time.

Performance will vary according to hardware, database
configuration, data types and network conditions.

## Testing and Validation

DBPump includes automated unit and integration tests
covering database adapters, metadata, migration operations,
the public Python API and data integrity.

### v0.2.0 Release Validation

| Validation | Result |
|---|---|
| Automated tests | 23 passed |
| Supported migration paths | 4 tested |
| Compiled Python API | Passed |
| Command-line regression testing | Passed |
| One million record Python API round trip | Passed |
| Missing or changed rows in API round trip | 0 |
| Unexpected rows in API round trip | 0 |
| Compiled PostgreSQL export | Passed |
| Compiled SQLite restore | Passed |
| Binary wheel inspection | Passed |

The compiled distribution is tested independently
of the private development environment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core migration engine and public API |
| Apache Arrow | Columnar data processing |
| ADBC | Native database connectivity |
| Apache Parquet | Portable data storage |
| Zstandard | Data compression |
| Pydantic | Metadata validation |
| Typer | Command-line interface |
| Rich | Live progress reporting |
| Cython | Compiled binary distribution |
| Pytest | Automated testing |
| uv | Dependency and environment management |

## Design Principles

- Performance at enterprise scale.
- Bounded memory consumption.
- Native database bulk operations.
- Database-independent architecture.
- Unified command-line and programmatic interfaces.
- Data integrity and precision.
- Local execution.
- Minimal operational overhead.

## Current Limitations

DBPump v0.2.0 is an early public preview.

The current compiled distribution supports Windows x64
and Python 3.14.

Advanced data types, complete schema fidelity, indexes,
foreign keys, sequences and transactional recovery are
not comprehensively supported.

Failed migrations may leave partially imported tables.

Use test databases and verify migrated data before
considering production use.

## Roadmap

### Released

- [x] SQLite support.
- [x] PostgreSQL support.
- [x] Bidirectional cross-database migration.
- [x] Portable compressed dump format.
- [x] Command-line interface.
- [x] Compiled binary distribution.
- [x] Public Python API.
- [x] Selective table export.
- [x] Programmable progress callbacks.

### Planned

- [ ] Microsoft SQL Server support.
- [ ] Oracle Database support.
- [ ] MySQL support.
- [ ] Linux and macOS distributions.
- [ ] Parallel export and import.
- [ ] Direct database-to-database streaming.
- [ ] Advanced schema conversion.
- [ ] Data masking and anonymisation.
- [ ] Restartable migrations.
- [ ] Advanced data integrity validation.
- [ ] Cloud storage integration.
- [ ] Enterprise audit reporting.
- [ ] Commercial licensing.

## Editions

DBPump is intended to be distributed as a single software
package with two editions:

- **Community** - Free core database migration functionality.
- **Commercial** - Extended enterprise capabilities enabled
  through licence activation.

Commercial licensing is planned for a future release.

## Project Status

**v0.2.0 - Public Python API Available**

| Release | Milestone |
|---|---|
| v0.1.0 | Initial public release, SQLite and PostgreSQL migration |
| v0.2.0 | Public Python API and unified CLI architecture |
| v0.3.0 | Microsoft SQL Server support (planned) |

[Download DBPump v0.2.0](https://github.com/betterinfotech/dbpump/releases/tag/v0.2.0)

[View All Releases](https://github.com/betterinfotech/dbpump/releases)

## Author

**Shane Wilson**

Senior Software Engineer, Technical Lead and Solution Architect
specialising in Python, enterprise databases, cloud architecture
and high-performance data engineering.

GitHub: https://github.com/betterinfotech

## Intellectual Property

DBPump is proprietary software.

This public repository provides product documentation,
performance benchmarks, usage examples and compiled
software distributions.

The implementation source code is maintained separately
in a private repository.

Copyright (c) 2026 Better Info Tech. All rights reserved.
