# Database Management System (DBMS)

Welcome to the semester! Teaching Database Management Systems (DBMS) to sophomores is a sweet spot—they know enough coding to build things, but they usually have no idea how catastrophically data can break without proper structure.

This 15-week syllabus is designed to take them from "What is a database?" to writing complex queries, normalizing schemas, and understanding what happens under the hood when a system crashes.

Course Overview: CS 201 - Database Management Systems  
Target Audience: 2nd-Year Computer Science / IT Students  

## Prerequisites: 
- Data Structures & Algorithms  
- Object-Oriented Programming  

## Course Objective: 
- To understand the theory behind relational and non-relational databases, master SQL, design robust database schemas, and comprehend transaction internals.  

## Grading Breakdown
| Component               | Percentage |
|-------------------------|------------|
| Assignments & Labs      | 25%        |
| Midterm Exam            | 20%        |
| Term Project (Group)    | 25%        |
| Final Exam              | 30%        |

| Week  | Topic                                   | Core Concepts Covered                                                   | Practical/Lab Focus                                      |
|-------|-----------------------------------------|------------------------------------------------------------------------|---------------------------------------------------------|
| Week 1| Introduction to DBMS                    | File systems vs. DBMS, 3-schema architecture, data independence.      | Setting up PostgreSQL/MySQL environment.                |
| Week 2| Data Modeling: The ER Model             | Entities, Attributes, Relationships, Cardinality, and Weak Entities.  | Drawing Entity-Relationship Diagrams (ERDs).           |
| Week 3| The Relational Model                     | ER-to-Relational mapping, integrity constraints (Primary/Foreign Keys).| Converting ERDs into relational schemas.                |
| Week 4| Relational Algebra                       | Relational algebra operations: σ (select), π (project), ⋈ (join), set operations.| Solving logical query problems without code.            |
| Week 5| SQL Basics: DDL & DML                   | CREATE, ALTER, DROP, INSERT, UPDATE, DELETE, basic SELECT.            | Writing foundational SQL DDL and DML scripts.          |
| Week 6| Intermediate SQL                        | Aggregate functions (GROUP BY, HAVING), Joins (Inner, Left, Right, Outer).| Querying multi-table databases.                          |
| Week 7| Advanced SQL                           | Subqueries (correlated vs. uncorrelated), Views, and basic Triggers.  | Project Proposal Due. Lab on complex data retrieval.    |
| Week 8| Midterm & Database Design Theory        | Midterm Exam (Theoretical & SQL) + Introduction to Redundancy Issues.| No lab (Exam week).                                    |
| Week 9| Normalization (Part 1)                 | Functional Dependencies, 1NF, 2NF, and 3NF.                           | Identifying anomalies and normalizing messy tables.     |
| Week 10| Normalization (Part 2)                 | Boyce-Codd Normal Form (BCNF), Lossless Join, and Dependency Preservation.| Decomposing schemas into BCNF.                          |
| Week 11| Transaction Management                  | Concept of a Transaction, ACID Properties, States of a Transaction.   | Simulating concurrent execution issues manually.        |
| Week 12| Concurrency Control & Recovery          | Lock-based protocols (2PL), Deadlocks, Write-Ahead Logging (WAL).    | Analyzing schedules for serializability.                |
| Week 13| Storage & Indexing                      | File organization, Primary vs. Secondary Indexes, B-Trees and B+ Trees.| Performance tuning: Analysing query execution plans (EXPLAIN). |
| Week 14| Beyond Relational: NoSQL & AI Trends    | Introduction to NoSQL (Document, Key-Value), CAP Theorem, Vector Databases.| Basic CRUD operations in MongoDB.                       |
| Week 15| Course Wrap-Up & Project Showcases      | Final Project Presentations, Code Reviews, and Final Exam Review.     | Submission of complete database application.            |


## Key Course Pillars

### 1. The Term Project: "Build a Real-World App"
   
Students will work in groups of 3 to design and implement a full-stack application backed by a relational database.

   - Milestone 1 (Week 7): ER Diagram & Schema Design.

   - Milestone 2 (Week 11): Normalization report and populated SQL database.

   - Milestone 3 (Week 15): Working application demo with a functional backend API talking to their database.


### 2. The Practical Approach
   
Theory without practice breeds terrible DBAs. Every theoretical lecture on syntax or normalization is immediately followed by a hands-on lab. For instance, in Week 13, they won't just learn what a B+ Tree is; they will run EXPLAIN ANALYZE on a query before and after adding an index to physically see the performance leap.

### 3. Essential Software & Tools

  - **RDBMS**: PostgreSQL (preferred for its strict adherence to SQL standards) or MySQL.
  - **NoSQL**: MongoDB.
  - **Design Tools**: Lucidchart, Draw.io, or proprietary ERD tools in DataGrip/DBeaver.