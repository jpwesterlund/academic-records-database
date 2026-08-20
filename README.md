# Academic Records Database in Oracle SQL

This project is an Oracle SQL database for managing college academic records, including students, faculty, courses, sections, enrollments, academic status history, and graduate thesis work.

I originally built the database as a modeling assignment and later reworked it into a portfolio project with a cleaner schema, reusable reporting queries, an ER diagram, an Oracle metadata utility, and a small query optimization example.

## Database Design

The schema is organized around five main areas:

* **People:** `Student`, `Faculty`, `Department`
* **Academic structure:** `Course`, `Section`, `Term`, `CourseMode`
* **Enrollment:** `Enrollment`, `CourseStatus`
* **Student progression:** `StudentStatus`, `StudentStatusHistory`
* **Graduate work:** `GraduateThesis`, `ThesisCommitteeMember`

Rather than storing all academic information directly on the student or course records, I separated data that changes over time or represents many to many relationships into its own tables.

For example, `StudentStatusHistory` preserves changes in a student's enrollment status instead of overwriting the previous value. `Enrollment` connects students to individual course sections, while `ThesisCommitteeMember` allows a graduate thesis to have multiple faculty committee members.

## Relational Design

Several relationships required more than straightforward primary and foreign keys.

### Faculty supervision

`Faculty` contains a self-referencing relationship so one faculty member can supervise another. This keeps supervision within the faculty model without requiring a separate table for a one to many hierarchy.

### Course prerequisites

`Course` also uses a self-reference to represent prerequisite relationships between courses.

### Course sections

Courses and sections are modeled separately so a course can be offered multiple times across different terms. A section identifies a specific offering using its course, term, and section number rather than treating every offering as a separate course.

### Student status history

Student status is stored historically rather than only as a current value. This makes it possible to query changes over time, including students who have had multiple leave periods.

### Graduate thesis work

A student may have zero or one graduate thesis. Thesis committee membership is modeled separately so multiple faculty members can participate in the same thesis while retaining their individual relationships to it.

## Data Integrity

The schema uses database constraints to enforce relationships and prevent invalid data where possible.

These include:

* Primary and foreign keys
* `NOT NULL` constraints
* `CHECK` constraints
* `UNIQUE` constraints
* Self-referencing foreign keys
* Referential relationships between lookup and transactional tables

Keeping these rules in the schema means data integrity does not depend entirely on application side validation.

## Views and Reporting

The repository includes reusable SQL for common academic reporting tasks.

One view, `ActiveStudentAdvisor`, identifies currently active students and associates them with their faculty advisors. Because student status is historical, the view uses the most recent status record rather than assuming every record in `StudentStatusHistory` represents the student's current state.

Additional reports include:

* Course enrollment by term and section
* Course prerequisites
* Active students and their advisors
* Thesis committee membership
* Students with multiple leave periods

These queries exercise joins across the schema and turn the normalized tables into information that could be used for administrative reporting.

## Oracle Metadata Utility

The `admin/describe_table.sql` script queries Oracle's data dictionary to produce table metadata similar to `DESCRIBE`, including column information and comments.

The utility accepts a schema owner and table name so it can be reused against different tables rather than being tied specifically to this project.

## Query Plan and Indexing Example

The `performance/indexing_and_explain_plan.sql` script provides a small example of examining query performance with Oracle's `EXPLAIN PLAN` and `DBMS_XPLAN.DISPLAY()`.

The script compares execution behavior before and after adding an index to demonstrate how indexing can affect the optimizer's approach to retrieving data.

This is intended as an introductory optimization example rather than a full performance benchmark.

## ER Diagram

The repository includes an entity relationship diagram matching the final portfolio schema.

![Academic Records Database entity relationship diagram](docs/erd.drawio.png)

The ERD provides a visual reference for the tables, keys, and relationships described above.

## Repository Structure

```text
academic-records-database/
├── README.md
├── schema.sql
├── seed_data.sql
├── views.sql
├── reports.sql
├── setup_reset.sql
├── admin/
│   └── describe_table.sql
├── performance/
│   └── indexing_and_explain_plan.sql
└── docs/
    └── erd.drawio.png
```

### Main files

* **`schema.sql`** — creates tables and relational constraints
* **`seed_data.sql`** — inserts sample academic records
* **`views.sql`** — creates reusable database views
* **`reports.sql`** — contains academic reporting queries
* **`setup_reset.sql`** — resets the schema for a clean rebuild
* **`admin/describe_table.sql`** — queries Oracle metadata for table information
* **`performance/indexing_and_explain_plan.sql`** — demonstrates basic execution plan analysis and indexing

## Running the Database

Run the scripts in the following order:

1. `setup_reset.sql` *(optional for a clean rebuild)*
2. `schema.sql`
3. `seed_data.sql`
4. `views.sql`
5. `reports.sql`

The metadata and performance scripts can be run independently after the main schema has been created.

## Author

J.P. Westerlund
