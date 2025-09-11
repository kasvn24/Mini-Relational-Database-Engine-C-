## Mini Relational Database Engine (Software Engineering)

### Overview
This project is a minimalist relational database engine implemented in C++. It demonstrates the core ideas behind relational algebra and simple query processing, including relation representation, selection, projection, renaming, joins, and basic relational operations. It can serve as a learning resource for database internals, a foundation for classroom assignments, or a starting point for further experimentation.

### Key Features
- **In-memory relations**: Simple data structures for attributes and tuples
- **Relational algebra operations**:
  - **Selection** (filter rows by predicate)
  - **Projection** (select subset of attributes)
  - **Renaming** (attributes)
  - **Join** (combine relations on common attributes)
  - **Union/Intersection/Difference** (if implemented in your version)
- **Composability**: Operations can be composed to build more complex queries
- **Clear C++ source**: Compact, readable C++ illustrating the concepts

### Repository Structure
```
rdb.h               // Core data structures and interfaces
rdb-basics.cpp      // Basic relational operations (selection, projection, renaming)
rdb-join.cpp        // Join operation(s)
rdb-attr.cpp        // Attribute utilities and helpers
rdb-main.cpp        // Example entry point / demo driver
```

### Build
The project uses standard C++ and has no external dependencies.

- **Requirements**: A C++ compiler supporting C++11 or later (e.g., `g++`, `clang++`).

Build with `g++`:
```bash
g++ -std=c++11 -O2 -Wall rdb-main.cpp rdb-basics.cpp rdb-join.cpp rdb-attr.cpp -o mini-rdb
```

Or with `clang++`:
```bash
clang++ -std=c++11 -O2 -Wall rdb-main.cpp rdb-basics.cpp rdb-join.cpp rdb-attr.cpp -o mini-rdb
```

### Run
After building, run the demo:
```bash
./mini-rdb
```

The demo in `rdb-main.cpp` constructs example relations and applies relational operations, printing results to stdout. You can modify `rdb-main.cpp` to try additional operations and datasets.

### Usage Examples
Below are conceptual examples of how operations are typically composed in the driver. Exact API names may differ based on `rdb.h`:

```cpp
// Construct relations and attributes
Relation employees = makeEmployees();
Relation departments = makeDepartments();

// Selection: employees with salary > 70000
Relation highEarners = select(employees, [](const Tuple& t){ return t["salary"].asInt() > 70000; });

// Projection: keep only name and dept_id
Relation empNames = project(highEarners, {"name", "dept_id"});

// Join: attach department names on dept_id
Relation withDept = join(empNames, departments, {"dept_id"});

// (Optional) Renaming example
Relation renamed = rename(withDept, {{"name", "employee_name"}, {"dept_name", "department"}});

print(renamed);
```

Adjust these snippets to match the actual function names and types found in `rdb.h`, `rdb-basics.cpp`, and `rdb-join.cpp`.

### Extending the Engine
- Add parsing to accept a tiny query language and translate to relational operations
- Implement set operations (union, intersection, difference) if not present
- Add aggregation and grouping primitives
- Persist relations to disk or add CSV import/export
- Introduce simple cost-based or rule-based optimization

### Contributing
Contributions are welcome! If you find a bug or want to add a feature:
- Open an issue with details and repro steps
- Fork the repo and create a feature branch
- Add tests or a demo to `rdb-main.cpp`
- Open a pull request describing the change and its rationale

### License
This project is provided for educational purposes. If you intend to publish, please add a license of your choice (e.g., MIT) and update this section accordingly.

### Acknowledgments
Inspired by classical relational algebra and database systems textbooks and courses.


