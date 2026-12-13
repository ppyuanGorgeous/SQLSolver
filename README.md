# SQLSolver

A Java tool for checking SQL query equivalence under a supplied relational schema. It exposes a command-line interface and a Java API, using Apache Calcite for query parsing/planning and Z3-backed reasoning over symbolic query representations and linear integer arithmetic.

## Capabilities and architecture

- Compare individual query pairs or aligned lists of queries.
- Parse schemas and SQL into query plans, preprocess expressions, and translate plans into symbolic forms for equivalence checking.
- Return `EQ`, `NEQ`, `UNKNOWN`, or `TIMEOUT` results.
- Configure solver time budgets and run the included benchmark/test inputs.

```text
SQL pair + schema
  -> Calcite parsing and relational plans
  -> preprocessing and U-expression translation
  -> arithmetic reasoning and Z3
  -> verification result
```

| Directory | Contents |
| --- | --- |
| `api` | CLI entry point, public verification API, query/schema adapters |
| `sql` | SQL ASTs, relational plans, schema handling, preprocessing |
| `superopt` | Equivalence logic, symbolic expressions, arithmetic translation, optimizer utilities |
| `common` | Shared utilities |
| `stmt` | Query/schema data access and testbed support |
| `lib` | Bundled ANTLR and Z3 Java/native libraries |
| `sqlsolver_data` | Schemas, query pairs, benchmark fixtures, and supporting data |

## Requirements

- Java 17.
- A Linux x86-64 environment for the checked-in `libz3.so` and `libz3java.so` binaries.
- Network access for the initial Gradle distribution and Maven dependencies.

The Gradle wrapper selects Gradle 7.4. The project references `lib/z3-4.13.0.jar` and includes ANTLR 4.8. Other operating systems or CPU architectures require compatible Z3 Java/JNI/native libraries; changing only a library search path does not make the bundled Linux binaries portable.

## Build

Run from the repository root:

```sh
java -version
sh gradlew compileJava
sh gradlew fatJar
ls build/libs
```

The executable JAR is generated under `build/libs`. Select that output for the CLI examples below. Use `gradlew.bat` on Windows only after providing compatible native dependencies.

Make the bundled native libraries available before running the CLI or Java API:

```sh
export LD_LIBRARY_PATH="$PWD/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

## Command-line usage

Create two UTF-8 files containing one SQL statement per line. Statements at the same line number are compared, so the files must have matching query counts. Put the shared `CREATE TABLE` statements and supported constraints in a separate schema file.

For example:

`query1.sql`:

```sql
SELECT i, j FROM a
```

`query2.sql`:

```sql
SELECT t.col1, t.col2 FROM (SELECT i AS col1, j AS col2 FROM a) AS t
```

`schema.sql`:

```sql
CREATE TABLE a (i INT PRIMARY KEY, j INT, k INT);
```

Set `SQLSOLVER_JAR` to the generated JAR's actual path, then run:

```sh
export SQLSOLVER_JAR=/absolute/path/to/generated.jar
java -Djava.library.path="$PWD/lib" -jar "$SQLSOLVER_JAR" \
  -sql1=query1.sql -sql2=query2.sql -schema=schema.sql \
  -print -output=results.txt
```

| Option | Meaning |
| --- | --- |
| `-sql1=PATH` | First query file |
| `-sql2=PATH` | Second query file |
| `-schema=PATH` | Shared schema file |
| `-print` | Print verification results to stdout |
| `-output=PATH` | Write one result per line to a file |
| `-help` | Show CLI help |

Queries must be accepted by the configured Calcite parser and the verifier's supported translation path. A parseable query is not necessarily a supported proof case.

## Java API

The public entry point is `sqlsolver.api.entry.Verification`:

```java
import sqlsolver.api.entry.Verification;
import sqlsolver.superopt.logic.VerificationResult;

String schema = "CREATE TABLE a (i INT PRIMARY KEY, j INT, k INT);";
VerificationResult result = Verification.verify(
    "SELECT i, j FROM a",
    "SELECT t.i, t.j FROM a AS t",
    schema);
System.out.println(result);
```

Overloads accept two equally sized `List<String>` values and a schema, optionally with a per-pair timeout in seconds. Additional overloads accept Calcite `RelNode` plans. Include the built JAR on the application's classpath and provide the native library path when running it.

## Configuration and results

`sqlsolver.properties` contains the Z3 budget in milliseconds:

```properties
sqlsolver.z3.timeout = 10000
```

| Result | Interpretation |
| --- | --- |
| `EQ` | The verifier reports the pair as equivalent |
| `NEQ` | The verifier reports the pair as not equivalent |
| `UNKNOWN` | No conclusion, including unsupported translation or an error |
| `TIMEOUT` | A verification/solver timeout was detected |

The verifier is incomplete for general SQL equivalence. Non-`EQ` outcomes require inspection; equivalent queries can still produce a negative or inconclusive result. API time limits are best-effort because native solver work may not stop immediately when interrupted.

## Tests and benchmark inputs

```sh
sh gradlew test
sh gradlew :api:test --tests sqlsolver.api.entry.VerificationTest
```

Tests cover API verification, query/schema handling, arithmetic proving, and SQL-related components. They require compatible native Z3 libraries. No new execution result or performance claim accompanies this documentation update.

Example benchmark inputs are stored in `sqlsolver_data/calcite/calcite_tests`, `sqlsolver_data/db_rule_instances/spark_tests`, and `sqlsolver_data/prepared/`. Benchmark files may alternate the two queries of each pair on adjacent lines; split them into aligned files before passing them to the CLI. Schemas are under `sqlsolver_data/schemas/`.

## License and notices

This README was rewritten for the current source snapshot.

See [LICENSE](LICENSE) for the Apache License 2.0 terms and [NOTICE.md](NOTICE.md) for retained project and research notices.
