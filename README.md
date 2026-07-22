
# 🏎️ Text2SQL Formula 1 V2

A Natural Language to SQL system that converts user questions into executable SQLite queries using a Large Language Model (LLM).

This version improves SQL generation accuracy by dynamically selecting only the relevant database schema and enriching the prompt with database descriptions.

---

# Features

- Natural Language → SQLite SQL
- Dynamic Schema Retrieval
- Database Description Integration (Data Catalog)
- Prompt Engineering for SQL Generation
- SQL Post-processing & Validation
- SQLite Execution
- Streamlit Web Interface
- Formula 1 Database Support

---

# Project Architecture

```
User Question
      │
      ▼
Relevant Schema Retrieval
      │
      ▼
Database Description
      │
      ▼
Prompt Builder
      │
      ▼
Gemma 3 (4B)
      │
      ▼
SQL Post Processing
      │
      ▼
SQLite Database
      │
      ▼
Results
```

---

# Dynamic Schema Retrieval

Instead of sending the entire database schema to the language model, the system identifies only the tables related to the user's question.

Example:

Question

```
Show drivers with their constructor names
```

Selected Tables

```
drivers
constructors
results
```

instead of sending

```
drivers
constructors
results
races
circuits
pitStops
lapTimes
qualifying
driverStandings
constructorStandings
...
```

Benefits

- Smaller prompt
- Faster inference
- Better SQL accuracy
- Less hallucination

---

# Database Description

Each table has a CSV description file containing:

- Column Name
- Data Type
- Column Description
- Value Description

Example

| Column | Description |
|---------|-------------|
| driverId | Unique driver identifier |
| forename | Driver first name |
| surname | Driver last name |

These descriptions are injected into the prompt, allowing the LLM to understand the database semantically rather than relying only on column names.

---

# Prompt Engineering

The prompt contains multiple safety and reasoning rules including:

- SQLite-only syntax
- Relationship constraints
- Join validation
- Alias validation
- Column existence checks
- Common SQL mistakes
- Examples of valid SQL queries

This significantly reduces SQL generation errors.

---

# SQL Validation

Generated SQL is automatically cleaned before execution.

Current fixes include:

- Removing Markdown
- Removing SQL prefixes
- Keeping only the first statement
- Converting TOP → LIMIT
- Replacing unsupported SQLite functions
- Basic alias correction

Unsafe statements are rejected automatically.

Blocked statements include

- DROP
- DELETE
- UPDATE
- INSERT
- ALTER
- CREATE
- TRUNCATE
- REPLACE

---

# Technologies

- Python
- Streamlit
- Ollama
- Gemma 3 (4B)
- SQLite
- Pandas

---

# Project Structure

```
text2sql-formula1-v2

│
├── app.py
├── db.py
├── llm.py
├── formula_1.sqlite
├── database_description/
├── requirements.txt
└── README.md
```

---

# Example

### Question

```
Show race names together with circuit names.
```

Generated SQL

```sql
SELECT
    r.name AS race_name,
    c.name AS circuit_name
FROM races r
JOIN circuits c
ON r.circuitId = c.circuitId;
```

---

### Question

```
Show race winners.
```

Generated SQL

```sql
SELECT
    ra.name AS race_name,
    d.forename,
    d.surname
FROM results re
JOIN races ra
ON re.raceId = ra.raceId
JOIN drivers d
ON re.driverId = d.driverId
WHERE re.position = 1;
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/<username>/text2sql-formula1-v2.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Ollama

```bash
ollama run gemma3:4b
```

Start Streamlit

```bash
streamlit run app.py
```

---

# Future Improvements

- Embedding-based Schema Retrieval
- Vector Search
- Multilingual Question Support
- Automatic SQL Repair
- Support for Multiple Databases
- RAG-based Data Dictionary Retrieval

---

# Version Comparison

| Feature | V1 | V2 |
|----------|----|----|
| Basic Prompt | ✅ | ✅ |
| Dynamic Schema Retrieval | ❌ | ✅ |
| Database Description | ❌ | ✅ |
| Prompt Engineering | Basic | Advanced |
| SQL Validation | ❌ | ✅ |
| SQL Post-processing | ❌ | ✅ |
| Stronger LLM | ✅ | ✅ Improved |

---

# License

This project is released under the MIT License.