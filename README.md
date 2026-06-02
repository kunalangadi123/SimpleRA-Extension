# SimpleRA Integrated Database Engine

SimpleRA is an integer-only, page-based relational database engine extended with graph analytics, external-memory query operators, and transaction-level concurrency-control simulation. This repository integrates the three course-project phases into a single C++ system that can load CSV relations, evaluate relational algebra commands, manage graph data using the same storage layer, and simulate Strict 2PL transactions with wait-die deadlock prevention.

The project is intentionally small enough to study end to end, but it implements several real database-system ideas: block/page storage, buffer management, cursor-based scans, catalog metadata, external sorting, partition hash join, grouped aggregation, graph traversal over disk-backed tables, and lock scheduling.

## Contents

- [What This Project Does](#what-this-project-does)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Build and Run](#build-and-run)
- [Commands Supported](#commands-supported)
- [Example Workflows](#example-workflows)
- [Implementation Details](#implementation-details)
- [Testing and Sample Data](#testing-and-sample-data)
- [Limitations and Assumptions](#limitations-and-assumptions)
- [Project Evolution](#project-evolution)
- [Highlights](#highlights)

## What This Project Does

SimpleRA accepts commands through an interactive shell:

```text
> LOAD EMPLOYEE
> PRINT EMPLOYEE
> R <- SELECT Salary >= 50000 FROM EMPLOYEE
> EXPORT R
> QUIT
```

Every command follows the same execution pipeline:

```text
User Query -> Syntactic Parser -> Semantic Parser -> Executor
```

Loaded CSV files are split into page files under `data/temp/`. Operators scan those pages through cursors and the buffer manager, so the code behaves like a tiny disk-backed DBMS rather than an in-memory-only script.

The integrated version supports three major workloads:

1. Relational algebra over integer CSV tables.
2. Graph loading, printing, exporting, degree queries, and shortest-path materialization.
3. Transaction schedule simulation using Strict Two-Phase Locking and wait-die.

## Key Features

### Relational Engine

- Loads integer CSV tables from `data/`.
- Stores loaded relations as fixed-size page files in `data/temp/`.
- Maintains table metadata in a table catalog.
- Supports cursor-based table scans.
- Supports projection, selection, cross product, rename, export, print, clear, and list commands.
- Tracks table-level metadata such as row count, column count, page count, rows per page, and distinct-value statistics during load.

### External-Memory Operators

- Runtime buffer-size configuration with `SETBUFFER K`.
- Stable external sort with multi-column ascending/descending keys.
- Optional partial sorting of only `TOP X` and/or `BOTTOM Y` ranges.
- Partition hash join with support for attribute equality and arithmetic equality.
- Join-side `WHERE` filter pushdown.
- Optional join projection.
- Group-by aggregation using external sort followed by a streaming grouped scan.
- Aggregate overflow detection before materializing integer results.

### Graph Subsystem

- Loads directed and undirected graphs from node and edge CSV files.
- Represents each graph internally as two SimpleRA tables: one node table and one edge table.
- Reuses the relational catalog, page layout, buffer manager, and cursor abstraction.
- Sorts edge tables by source node for adjacency-style scans.
- Duplicates undirected edges internally so graph traversal can use the same source-based scan path.
- Supports graph print, export, degree, and shortest-path commands.
- `PATH` can filter node and edge attributes and materializes the discovered path as a new graph.

### Transaction Simulation

- Reads transaction schedules from `data/*.txt`.
- Validates referenced loaded tables and page numbers before simulation.
- Uses page-level shared and exclusive locks.
- Enforces Strict Two-Phase Locking by releasing locks only on commit or abort.
- Uses wait-die deadlock prevention with transaction timestamps.
- Supports shared-to-exclusive lock upgrade when the requester is the only shared owner.
- Logs lock requests, grants, waits, aborts, rollbacks, restarts, commits, reads, writes, and unlocks.
- Writes output to `data/<schedule_base>_output.txt`.

## System Architecture

The code is organized around a compact DBMS-style runtime.

```text
server.cpp
  |
  |-- tokenizes each input command
  |-- syntacticParse()
  |-- semanticParse()
  |-- executeCommand()
          |
          |-- executors/*.cpp
          |-- Table / Graph objects
          |-- Cursor
          |-- BufferManager
          |-- Page
```

### Main Components

| Component | Files | Responsibility |
| --- | --- | --- |
| Interactive server | `src/server.cpp` | Reads commands, tokenizes input, resets per-command parser state, dispatches parsing and execution. |
| Syntactic parser | `src/syntacticParser.*` and executor parse functions | Identifies command type and stores parsed fields in `ParsedQuery`. |
| Semantic parser | `src/semanticParser.*` and executor semantic functions | Checks relation existence, column validity, graph existence, page validity, and command-specific constraints. |
| Executor dispatcher | `src/executor.*` | Routes parsed commands to the correct executor implementation. |
| Table model | `src/table.*` | Stores table metadata, loads CSVs, blockifies rows, exports tables, and manages table lifecycle. |
| Page model | `src/page.*` | Represents one disk page/block as rows of integers. |
| Cursor | `src/cursor.*` | Scans a table row by row while loading pages through the buffer manager. |
| Buffer manager | `src/bufferManager.*` | Simulates a fixed-size FIFO page buffer and writes/deletes page files. |
| Table catalog | `src/tableCatalogue.*` | Tracks loaded and generated relations. |
| Graph catalog | `src/graphCatalogue.*` | Tracks loaded and generated graphs. |
| Graph model | `src/graph.*` | Couples node and edge tables under one graph name and directedness flag. |
| Lock manager | `src/lockManager.*` | Manages page-level lock state, ownership, lock upgrades, and wait-die decisions. |
| External sort helper | `src/phase2_external_sort.*` | Generates sorted runs and performs K-way merge using the buffer budget. |


## Build and Run

### Requirements

- C++17 compiler, tested with `g++`.
- `make`.
- A Unix-like shell environment is recommended.

This project uses Unix utilities in a few places:

- `server.cpp` calls `rm -rf` and `mkdir` to reset `data/temp`.
- Graph loading/path materialization use `cp`, `head`, `tail`, `sort`, and `mv`.
- The Makefile uses `rm`.

On Windows, use WSL, Git Bash, MSYS2, or another environment that provides these commands.

### Compile

From the repository root:

```bash
cd src
make clean
make
```

This creates the executable:

```text
src/server
```

### Run

From `src/`:

```bash
./server
```

The server starts an interactive prompt:

```text
>
```

Exit with:

```text
QUIT
```

### Notes About Runtime Files

- The server recreates `../data/temp` on startup.
- Loaded tables and generated intermediate relations are stored as temporary page files.
- New or modified tables become persistent only after `EXPORT`.
- New or modified graphs become persistent only after `EXPORT GRAPH`.
- Function-call logging is written to `src/log`.

## Commands Supported

Commands are case-sensitive in the current implementation, and examples use uppercase keywords. CSV files and schedule files are stored under `data/`; loaded tables and intermediate outputs are represented internally as pages under `data/temp/`.

This section is split into two parts:

- **Already supported SimpleRA commands**: commands inherited from the base SimpleRA engine and still supported in the integrated build.
- **Implemented project extensions**: commands added during the course-project phases for buffer-aware relational processing, graph queries, and transaction simulation.

### Already Supported SimpleRA Commands

Base table inputs are CSV files named `data/<relation>.csv`. The first row is the header, column names must be unique, values must be integers, cells must not be empty, and identifiers should not contain spaces.

#### LOAD

Loads `data/<relation>.csv` into the system and blockifies it into page files.

```text
LOAD <relation>
```

Input format:

- File path: `data/<relation>.csv`
- First row: comma-separated column names.
- Remaining rows: comma-separated integer values.

Output:

- Creates a loaded relation in the table catalog.
- Creates page files under `data/temp/`.
- Prints the loaded table's column count and row count.

Example:

```text
LOAD EMPLOYEE
```

#### LIST TABLES

Lists all currently loaded or generated relations.

```text
LIST TABLES
```

Input: none.

Output: relation names followed by total relation count.

Example:

```text
LIST TABLES
```

#### PRINT

Prints table rows and row count.

```text
PRINT <relation>
```

Input: a relation currently present in the table catalog.

Output: table header, rows, and total row count.

Example:

```text
PRINT EMPLOYEE
```

#### EXPORT

Writes a loaded or generated table back to `data/<relation>.csv`.

```text
EXPORT <relation>
```

Input: a relation currently present in the table catalog.

Output: persistent CSV file at `data/<relation>.csv`.

Example:

```text
EXPORT EMPLOYEE
```

#### CLEAR

Removes a table from the catalog and deletes its temporary page files.

```text
CLEAR <relation>
```

Input: a relation currently present in the table catalog.

Output: removes the relation from the running session. Export first if the generated or modified table should be kept.

Example:

```text
CLEAR EMPLOYEE
```

#### RENAME

Renames a column in a loaded relation's metadata.

```text
RENAME <old_column> TO <new_column> FROM <relation>
```

Input: loaded relation, existing source column, and a target column name that does not already exist.

Output: updates the in-memory column metadata. Use `EXPORT` to persist the renamed table.

Example:

```text
RENAME Salary TO AnnualSalary FROM EMPLOYEE
```

#### QUIT

Ends the session.

```text
QUIT
```

Output: ends the interactive session. Temporary data that was not exported is discarded.

Example:

```text
QUIT
```

Base relational algebra commands create derived relations using assignment syntax.

#### SELECT

Creates a new relation by filtering rows.

```text
<result> <- SELECT <column> <op> <column_or_integer> FROM <relation>
```

Input: a loaded source relation and either a column-vs-column or column-vs-integer condition.

Output: a new temporary relation named `<result>`. If no rows match, the executor prints `Empty Table`.

Supported operators:

```text
<  >  <=  >=  =<  =>  ==  !=
```

Examples:

```text
HighEarners <- SELECT Salary >= 70000 FROM EMPLOYEE
SameDept <- SELECT DeptID == ManagerDeptID FROM EMPLOYEE
```

#### PROJECT

Creates a new relation with a subset of columns.

```text
<result> <- PROJECT <col1>, <col2>, ... FROM <relation>
```

Input: a loaded relation and one or more existing column names.

Output: a new temporary relation containing only the selected columns.

Because the tokenizer treats commas as separators, both of these forms work:

```text
Projected <- PROJECT EmpID, Salary FROM EMPLOYEE
Projected <- PROJECT EmpID Salary FROM EMPLOYEE
```

#### CROSS

Computes the Cartesian product of two relations.

```text
<result> <- CROSS <relation1> <relation2>
```

Input: two loaded relations.

Output: a new temporary relation containing every row pair from the two inputs.

If column names collide, the executor prefixes them with relation names. If a relation is crossed with itself, the names are disambiguated with `1` and `2`.

#### DISTINCT

Parser and semantic checks exist, but the executor body is currently a scaffold and does not materialize a distinct table in this snapshot.

```text
<result> <- DISTINCT <relation>
```

Status: syntactically recognized, semantically validated, not fully executed.

Example:

```text
UniqueEmployees <- DISTINCT EMPLOYEE
```

#### INDEX

Parser and semantic checks exist for `BTREE`, `HASH`, and `NOTHING`, but index construction is not implemented in this snapshot.

```text
INDEX ON <column> FROM <relation> USING <BTREE|HASH|NOTHING>
```

Status: syntactically recognized, semantically validated, not fully executed.

Example:

```text
INDEX ON EmpID FROM EMPLOYEE USING HASH
```

#### SOURCE

Parser and semantic checks exist for `data/<file>.ra`, but the executor is currently a scaffold.

```text
SOURCE <file>
```

Status: syntactically recognized, semantically validated, not fully executed.

Example:

```text
SOURCE sample
```

### Implemented Project Extensions

These commands were implemented across the project phases. They include buffer-aware relational operators, graph operations, and transaction scheduling.

#### SETBUFFER

Sets the global page-buffer capacity for subsequent operations.

```text
SETBUFFER <K>
```

Input: integer `K`.

Output: updates the global page-buffer capacity used by subsequent page loads and external-memory operators.

Constraints:

- `2 <= K <= 10`
- Can be called multiple times during a session.
- Already loaded pages are not force-evicted immediately.

Example:

```text
SETBUFFER 4
```

#### SORT

Sorts a relation in place using external stable sort.

```text
SORT <relation> BY <col1>, <col2>, ... IN <ASC|DESC>, <ASC|DESC>, ... [TOP X] [BOTTOM Y]
```

Input: a loaded relation, one or more existing sort columns, and one sort direction per column.

Output: mutates the relation's temporary pages in place. Use `EXPORT <relation>` to write the sorted relation back to `data/<relation>.csv`.

Behavior:

- Multi-column keys are applied in order.
- `ASC` and `DESC` are specified per column.
- Equal-key rows preserve relative order through stable merge logic.
- With no `TOP` or `BOTTOM`, the entire relation is sorted.
- With `TOP X`, only the first `X` rows from the source snapshot are sorted and placed back at the top.
- With `BOTTOM Y`, only the last `Y` rows are sorted and placed back at the bottom.
- `TOP X` and `BOTTOM Y` cannot overlap.
- Sorting affects temporary pages; use `EXPORT` to persist to CSV.

Examples:

```text
SORT EMPLOYEE BY Salary IN DESC
SORT EMPLOYEE BY DeptID, Salary IN ASC, DESC
SORT EMPLOYEE BY Salary IN DESC TOP 10
SORT EMPLOYEE BY Salary IN DESC TOP 10 BOTTOM 5
```

#### JOIN

Creates a new relation using partition hash join.

```text
<result> <- JOIN <table1>, <table2> ON <join_condition> [WHERE <condition>] [PROJECT <attr_list>]
```

Input: two loaded relations, qualified join columns in `<table>.<column>` format, and optional filter/projection clauses.

Output: a new temporary relation named `<result>`. Empty join results are not materialized.

Supported join conditions:

```text
<table1.col> == <table2.col>
<table1.col> + <table2.col> == <number>
<table1.col> - <table2.col> == <number>
```

Optional `WHERE`:

```text
WHERE <table1.col> <op> <integer>
```

The `WHERE` clause applies to the first relation and is pushed into partitioning.

Optional `PROJECT`:

```text
PROJECT <table1.col>, <table2.col>, ...
```

Examples:

```text
J <- JOIN EMPLOYEE, DEPARTMENT ON EMPLOYEE.DeptID == DEPARTMENT.DeptID
J2 <- JOIN A, B ON A.x + B.y == 100
J3 <- JOIN A, B ON A.id == B.id WHERE A.score >= 50 PROJECT A.id, B.value
```

Implementation notes:

- Partition count is `BLOCK_COUNT - 1`, with a minimum of 1.
- Both relations are partitioned by normalized join key.
- For each partition pair, the smaller partition is used as the in-memory hash build side.
- Empty join results are not materialized.

#### GROUP BY

Creates one or more grouped aggregate relations.

```text
<result1>, <result2> <- GROUP BY <group_col1>, <group_col2> FROM <relation> HAVING <agg_expr> <op> <number_or_agg_expr> RETURN <return_agg1>, <return_agg2>
```

Input: a loaded relation, one or more group columns, a `HAVING` aggregate condition, and one return aggregate per result relation.

Output: one temporary result relation per `(result, group column, return aggregate)` pair. Each output relation has two columns: the group value and the returned aggregate value.

Supported aggregates:

```text
MAX(col)
MIN(col)
SUM(col)
COUNT(col)
COUNT(*)
AVG(col)
```

Supported `HAVING` forms:

```text
Agg(col) <op> number
Agg(col) <op> Agg(col)
```

Examples:

```text
DeptSummary <- GROUP BY DeptID FROM EMPLOYEE HAVING COUNT(*) >= 1 RETURN AVG(Salary)
R1, R2 <- GROUP BY DeptID, Salary FROM EMPLOYEE HAVING COUNT(*) >= 1 RETURN MAX(Salary), COUNT(*)
```

Behavior:

- Each `(result, group column, return aggregate)` is processed independently.
- The source relation is externally sorted by the group column.
- Groups are scanned in one pass after sorting.
- `AVG` is integer-valued and rounds up for non-negative sums.
- Aggregate values are computed with `long long` internally.
- If a result value does not fit in signed 32-bit `int`, the result is not created and a semantic overflow error is printed.
- Empty qualifying outputs are not materialized.

Graph commands added in Phase 1 use node and edge CSVs as input and materialize graphs as ordinary SimpleRA tables internally.

#### LOAD GRAPH

Loads a directed or undirected graph.

```text
LOAD GRAPH <graph_name> <D|U>
```

Expected files:

```text
data/<graph_name>_Nodes_D.csv
data/<graph_name>_Edges_D.csv
```

or:

```text
data/<graph_name>_Nodes_U.csv
data/<graph_name>_Edges_U.csv
```

Node file format:

```csv
id,attr1,attr2
1,0,1
2,1,0
```

Edge file format:

```csv
src,dst,weight,attr1
1,2,7,1
```

Input rules:

- Node id is expected in column 0.
- Edge source is expected in column 0.
- Edge destination is expected in column 1.
- Edge weight is expected in column 2.
- Additional node and edge attributes may be used by `PATH` filters.

Output:

- Creates `<graph_name>_Nodes_D/U` and `<graph_name>_Edges_D/U` tables.
- Registers `<graph_name>` in the graph catalog.
- Prints loaded node and edge counts.

Example:

```text
LOAD GRAPH A D
LOAD GRAPH UA U
```

Behavior:

- Loads nodes first.
- Copies directed edges into `data/temp`.
- For undirected graphs, writes both original and reverse edges into the temp edge file.
- Sorts edge rows by source node using Unix `sort`.
- Loads node and edge tables into the table catalog.
- Registers the graph in the graph catalog.

#### PRINT GRAPH

Prints graph metadata and CSV data lines.

```text
PRINT GRAPH <graph_name>
```

Input: graph currently present in the graph catalog.

Output includes:

- Node count.
- Edge count.
- `D` or `U`.
- Node rows.
- Edge rows.

Example:

```text
PRINT GRAPH A
```

#### EXPORT GRAPH

Persists graph node and edge tables back to `data/`.

```text
EXPORT GRAPH <graph_name>
```

Input: graph currently present in the graph catalog.

Output:

- `data/<graph_name>_Nodes_D/U.csv`
- `data/<graph_name>_Edges_D/U.csv`

For undirected graphs, only one direction of each duplicated edge is exported.

Example:

```text
EXPORT GRAPH A
```

#### DEGREE

Computes the degree of a node.

```text
DEGREE <graph_name> <node_id>
```

Input: loaded graph and numeric node id.

Output: integer degree value, or `Node does not exist` if the node id is absent.

Behavior:

- For undirected graphs, counts source-matching edges in the internally duplicated edge table.
- For directed graphs, counts out-degree from the source-sorted edge table and in-degree with a full scan.
- If the node is absent, prints `Node does not exist`.

Example:

```text
DEGREE A 3
```

#### PATH

Finds a shortest path and materializes it as a result graph.

```text
<result_graph> <- PATH <graph_name> <source_node> <destination_node> [WHERE <conditions>]
```

Input: loaded graph, numeric source and destination node ids, and optional node/edge attribute filters.

Output:

- Prints `FALSE` if no valid path exists.
- Prints `TRUE <distance>` if a path is found.
- Creates a new result graph containing only the path nodes and path edges.

Condition syntax:

```text
<attribute>(N) == <value>
<attribute>(E) == <value>
<attribute>(N)
<attribute>(E)
ANY(N)
ANY(E)
```

Conditions can be combined with `AND`.

Examples:

```text
P <- PATH A 1 7
P2 <- PATH A 1 7 WHERE color(N) == 1
P3 <- PATH A 1 7 WHERE status(N) == 1 AND roadType(E) == 0
P4 <- PATH A 1 7 WHERE ANY(N) AND ANY(E)
```

Behavior:

- Uses Dijkstra-style traversal.
- Edge table is sorted by source node, so traversal starts near the relevant source block and scans locally.
- Node filters are applied before traversal.
- Edge filters are applied during adjacency expansion.
- If no path is found, prints `FALSE`.
- If a path is found, prints `TRUE <distance>` and creates a new graph containing only the path nodes and path edges.

The transaction command added in Phase 3 runs a schedule file through the Strict 2PL simulator.

#### TRANSACTION

Runs a transaction schedule simulation from `data/<input_file>`.

```text
TRANSACTION <input_file>
```

Input file: `data/<input_file>`.

Schedule format:

```text
BEGIN <txn_id>
READ <txn_id> <table_name> <page_number>
WRITE <txn_id> <table_name> <page_number>
COMMIT <txn_id>
```

Input rules:

- Referenced tables must already be loaded.
- Page numbers must be valid SimpleRA internal page indexes: `0` to `blockCount - 1`.

Output file: `data/<input_base>_output.txt`.

Example:

```text
LOAD EMPLOYEE
TRANSACTION p3test1.txt
```

Example schedule:

```text
BEGIN T1
READ T1 EMPLOYEE 0
WRITE T1 EMPLOYEE 0
COMMIT T1
```

Concurrency-control behavior:

- Page-level shared locks for reads.
- Page-level exclusive locks for writes.
- Strict 2PL: locks are released only at commit or abort.
- Wait-die deadlock prevention:
  - Older requester waits.
  - Younger requester aborts, rolls back, releases locks, and is scheduled for restart.
- Aborted transactions restart after non-aborted transactions finish, in timestamp order.
- Waiting transactions preserve per-transaction operation order by delaying later operations.

## Example Workflows

### Basic Relational Workflow

```text
LOAD EMPLOYEE
PRINT EMPLOYEE
HighEarners <- SELECT Salary >= 70000 FROM EMPLOYEE
Projected <- PROJECT EmpID, Salary FROM HighEarners
PRINT Projected
EXPORT Projected
QUIT
```

### External Sort and Group By

```text
LOAD P2_GB_AGG
SETBUFFER 4
SORT P2_GB_AGG BY group_id, value IN ASC, DESC
Summary <- GROUP BY group_id FROM P2_GB_AGG HAVING COUNT(*) >= 1 RETURN SUM(value)
PRINT Summary
EXPORT Summary
QUIT
```

### Partition Hash Join

```text
LOAD P2_JOIN_A
LOAD P2_JOIN_B
SETBUFFER 5
Joined <- JOIN P2_JOIN_A, P2_JOIN_B ON P2_JOIN_A.id == P2_JOIN_B.id PROJECT P2_JOIN_A.id, P2_JOIN_B.value
PRINT Joined
EXPORT Joined
QUIT
```

### Directed Graph Query

```text
LOAD GRAPH A D
PRINT GRAPH A
DEGREE A 1
PathResult <- PATH A 1 4
PRINT GRAPH PathResult
EXPORT GRAPH PathResult
QUIT
```

### Transaction Simulation

```text
LOAD EMPLOYEE
TRANSACTION p3test1.txt
QUIT
```

Then inspect:

```text
data/p3test1_output.txt
```

## Implementation Details

### Page-Based Storage

SimpleRA treats a page/block as the basic unit of I/O. During `LOAD`, a CSV table is split into page files:

```text
data/temp/<TableName>_Page0
data/temp/<TableName>_Page1
...
```

Rows are stored as integer vectors. `Table::blockify()` calculates `maxRowsPerBlock` from:

```text
BLOCK_SIZE * 1000 / (sizeof(int) * columnCount)
```

In this codebase, `BLOCK_SIZE` defaults to `1` and `BLOCK_COUNT` defaults to `10`.

### Buffer Manager

`BufferManager` simulates a limited page pool:

- `getPage(table, pageIndex)` reads a page through the pool.
- If the page is absent, it is inserted.
- If the pool is full, the oldest page is evicted.
- Page writes invalidate existing cached copies.
- `GLOBAL_BLOCK_ACCESS_COUNT` is incremented on page access and used by graph-oriented reporting/debugging.

`SETBUFFER K` updates the global buffer budget for future operations.

### Cursor Scans

`Cursor` abstracts row-by-row scans:

- It holds the current page.
- `getNext()` returns the next row.
- When a page is exhausted, it asks the table to advance to the next page.

This keeps executor code focused on relational or graph logic without hand-managing page transitions.

### External Stable Sort

`phase2_external_sort.cpp` implements:

1. Run generation:
   - Reads up to `BLOCK_COUNT * maxRowsPerBlock` rows.
   - Sorts each run using handwritten stable merge sort.
   - Writes each run as a temporary relation.
2. Merge passes:
   - Uses fan-in `BLOCK_COUNT - 1`, clamped to at least 2.
   - Uses a priority queue for K-way merge.
   - Uses stream index as a tie-breaker for stable equal-key behavior.
3. Cleanup:
   - Temporary run relations are removed through the table catalog.

### Partition Hash Join

`executors/join.cpp` implements partition hash join:

1. Normalize join keys into the first relation's key space.
2. Partition both relations into `BLOCK_COUNT - 1` partitions.
3. Push first-relation `WHERE` filters during partitioning.
4. For each partition pair, choose the smaller side as build input.
5. Probe the other side and stream output rows into result pages.
6. Delete temporary partitions.

### Grouped Aggregation

`executors/group_by.cpp` implements grouping as:

1. External sort input by group column.
2. Scan the sorted relation once.
3. Maintain aggregate state for the current group.
4. Evaluate `HAVING` when a group boundary is reached.
5. Emit the requested aggregate if the group qualifies.

Aggregate state is kept in `long long` and converted back to `int` only when writing result rows.

### Graph Storage and Traversal

Each graph is backed by two tables:

```text
<graph>_Nodes_D or <graph>_Nodes_U
<graph>_Edges_D or <graph>_Edges_U
```

The edge table is sorted by source node. This makes source-local graph scans efficient because `DEGREE` and `PATH` can binary-search toward the likely starting block and stop once the source id exceeds the target source.

`PATH` uses Dijkstra-style traversal with:

- A priority queue of `(distance, node)`.
- A `dist` map.
- A `parent` map to reconstruct the best path.
- Optional node and edge attribute filters.

When a path is found, the executor writes new node and edge CSV files for the result graph, reloads them through the normal graph loading path, and registers the result graph.

### Transaction Locking

`LockManager` stores:

- Lock state per page key: `table|page`.
- Current lock type: `NONE`, `SHARED`, `EXCLUSIVE`.
- Current owners.
- Locks held per transaction.
- Lock acquisition order for deterministic unlock logging.
- Transaction timestamps for wait-die.

The transaction executor:

1. Parses the whole schedule.
2. Validates relation and page references.
3. Processes operations in order.
4. Delays operations for waiting transactions.
5. Aborts younger conflicting requesters.
6. Releases locks on commit or abort.
7. Resumes waiting transactions when locks become available.
8. Restarts aborted transactions after the main schedule completes.

## Testing and Sample Data

The `data/` directory includes several datasets that can be used for manual verification:

- Small relational examples:
  - `EMPLOYEE.csv`
  - `DEPARTMENT.csv`
  - `WORKS_ON.csv`
  - `PROJECT.csv`
- Phase 2 operator datasets:
  - `P2_SORT_STABLE.csv`
  - `P2_SORT_RESTART.csv`
  - `P2_JOIN_A.csv`
  - `P2_JOIN_B.csv`
  - `P2_GB_AGG.csv`
  - `P2_GB_AVG.csv`
  - `P2_GB_PARTIAL.csv`
- Graph datasets:
  - `A_Nodes_D.csv`, `A_Edges_D.csv`
  - `UA_Nodes_U.csv`, `UA_Edges_U.csv`
  - `TEST_D_*`, `TEST_U_*`
  - stress graph files with `STRESS_D_*` and `STRESS_U_*`
- Transaction schedules:
  - `p3test1.txt`
  - `p3test2.txt`
  - `p3test3.txt`
  - `p3edge_*.txt`

There is no dedicated automated test harness in this snapshot. The sample inputs and expected/output files in `data/` serve as manual and regression-test material.

## Limitations and Assumptions

- The system is integer-only.
- CSV cells must be populated and parseable as integers.
- Identifiers should not contain spaces.
- There are no nested queries.
- There are no physical update/delete table operations.
- `WRITE` in transaction schedules is simulated and does not modify page contents.
- `DISTINCT`, `INDEX`, and `SOURCE` have parser/semantic scaffolding but no full executor implementation in this snapshot.
- `SORT` mutates temporary table pages in place and requires `EXPORT` to persist the change to CSV.
- Graph loading and graph path materialization rely on Unix shell tools.
- Directed graph degree is reported as in-degree plus out-degree.
- Undirected graphs are internally represented with duplicated reverse edges.
- `PATH` expects edge weights at column index 2.
- Transaction page numbers refer to internal SimpleRA page indexes.
- Transaction metadata resets for every `TRANSACTION` command.
- The project is single-process and single-threaded; transaction handling is a deterministic simulation, not actual concurrent execution.

## Project Evolution

This integrated version combines three course-project phases.

### Phase 1: Graph Subsystem

Added graph-aware parsing, semantic validation, execution, and cataloging:

- `LOAD GRAPH`
- `PRINT GRAPH`
- `EXPORT GRAPH`
- `DEGREE`
- `PATH`

The main design choice was to represent graphs using the existing page-based table engine. Nodes and edges are ordinary SimpleRA tables, while `Graph` and `GraphCatalogue` provide graph-level metadata.

### Phase 2: External-Memory Relational Operators

Added relational operators that respect the buffer/page model:

- `SETBUFFER`
- `SORT`
- `JOIN`
- `GROUP BY`

The major focus was implementing algorithms that work over page-backed relations rather than assuming all data fits in memory.

### Phase 3: Transaction Simulation

Added page-level transaction schedule simulation:

- `TRANSACTION <input_file>`
- Strict 2PL.
- Wait-die deadlock prevention.
- Lock upgrade handling.
- Abort, rollback, delayed-operation, and restart logging.

## Highlights

This project demonstrates:

- Systems programming in C++17.
- Query parsing and semantic validation.
- Page-oriented storage engine design.
- Buffer-manager simulation with FIFO replacement.
- Cursor-based relational scans.
- External merge sort over disk-backed pages.
- Partition hash join with predicate pushdown.
- Streaming grouped aggregation with overflow checks.
- Graph query processing on top of relational storage.
- Dijkstra-style shortest path over source-sorted edge pages.
- Strict 2PL concurrency-control simulation.
- Wait-die deadlock prevention and deterministic schedule logging.

## Attribution

This was developed as Team 19's course project. The phase reports in `docs/` document the original milestone-by-milestone implementation notes:

- `docs/Report.md`: graph subsystem.
- `docs/Report2.md`: external sort, join, group by, and buffer controls.
- `docs/Report3.md`: transaction simulation with Strict 2PL and wait-die.
