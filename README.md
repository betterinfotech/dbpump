# DBPump

**High-performance cross-platform database migration and data portability engine.**

Designed and developed by **Shane Wilson | Better Info Tech**

![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Python](https://img.shields.io/badge/Python-3.14-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)
![Tests](https://img.shields.io/badge/tests-19%20passed-brightgreen)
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

## Performance Highlights

- Up to **1.49 million rows per second** import throughput.
- **100 million records** exported in under 69 seconds.
- **14.6x compression** using Parquet and Zstandard.
- Only **160 MB peak memory** when exporting 100 million records from a 7.44 GB database.
- All four supported migration paths tested with 10 million records.

## Supported Database Platforms

| Database | Status |
|---|---|
| SQLite | Available |
| PostgreSQL | Available |
| Oracle Database | Planned |
| Microsoft SQL Server | Planned |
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
- Command-line interface.
- Compiled proprietary implementation.
- Automated unit and integration testing.

## Architecture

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

### Option 1: Download and Install

1. Visit the [DBPump Releases](https://github.com/betterinfotech/dbpump/releases) page.
2. Download `dbpump-0.1.0-cp314-cp314-win_amd64.whl`.
3. Open PowerShell.
4. Run the following commands:

```powershell
cd "$HOME\Downloads"

py -3.14 -m pip install .\dbpump-0.1.0-cp314-cp314-win_amd64.whl
```

### Option 2: Install Using uv (Recommended)

If you have uv installed, you can install DBPump directly
from GitHub without manually downloading the wheel.

```powershell
uv tool install --python 3.14 https://github.com/betterinfotech/dbpump/releases/download/v0.1.0/dbpump-0.1.0-cp314-cp314-win_amd64.whl
```

If you do not have uv installed, see the
[uv installation guide](https://docs.astral.sh/uv/getting-started/installation/).

## Getting Started

Once installed, DBPump is available directly from PowerShell.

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

You are now ready to export, restore and migrate databases.
Follow the Quick Start Demo below to perform your first migration.
## Quick Start Demo

Try DBPump with one million records without requiring
an external database server.

### Step 1: Create a sample database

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
```

Run:

```powershell
python create_sample.py
```

### Step 2: Export the database

```powershell
dbpump export --source sqlite --database employees.db --output demo.pump
```

### Step 3: Restore the database

```powershell
dbpump import --target sqlite --database restored.db --input demo.pump --trust-source-ddl
```

### Step 4: Verify the results

```powershell
python -c "import sqlite3; print(sqlite3.connect('restored.db').execute('SELECT COUNT(*) FROM employees').fetchone()[0])"
```

Expected result:

```text
1000000
```

You have successfully exported and restored one million records.

## Cross-Database Migration Examples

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
- PostgreSQL defaults to port 5432 and schema public.
- Use `--schema` to specify an alternative PostgreSQL schema.
- Database passwords are requested interactively.
- Passwords can also be supplied using the DBPUMP_PASSWORD
  environment variable.
- Target tables must not already exist.
- SQLite target database files must not already exist.
- Export directories must not already exist.
- Only use `--trust-source-ddl` with trusted dump files.
- Run each demonstration with fresh output paths and target tables.

## Performance Benchmarks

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

Benchmarks were conducted on a local development machine using
synthetic datasets. Import throughput excludes export time.
Performance will vary according to hardware, database
configuration, data types and network conditions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core migration engine |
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
- Data integrity and precision.
- Secure, local execution.
- Minimal operational overhead.

## Current Limitations

DBPump v0.1.0 is an early public preview.

Advanced data types, complete schema fidelity, indexes,
foreign keys, sequences and transactional recovery are
not comprehensively supported.

Failed migrations may leave partially imported tables.

Use test databases and verify migrated data before considering
production use.

## Roadmap

- Oracle Database support.
- Microsoft SQL Server support.
- MySQL support.
- Linux and macOS distributions.
- Parallel export and import.
- Direct database-to-database streaming.
- Advanced schema conversion.
- Data masking and anonymisation.
- Restartable migrations.
- Advanced data integrity validation.
- Cloud storage integration.
- Enterprise audit reporting.

## Editions

DBPump is intended to be distributed as a single software
package with two editions:

- **Community** - Free core database migration functionality.
- **Commercial** - Extended enterprise capabilities enabled
  through licence activation.

Commercial licensing is planned for a future release.

## Project Status

**v0.1.0 - Public Preview Available**

[Download DBPump](https://github.com/betterinfotech/dbpump/releases/tag/v0.1.0)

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
