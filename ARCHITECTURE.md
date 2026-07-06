# Grade Calculator - Architecture Overview

This document provides an overview of the Grade Calculator architecture, a CLI tool designed to calculate student grades and save results to files.

## System Architecture

```mermaid
graph TB
    User["👤 User"]
    CLI["CLI Interface<br/>Command Parser"]
    Input["Input Handler<br/>CSV/JSON Reader"]
    Calc["Grade Calculator<br/>Logic Engine"]
    Output["Output Handler<br/>File Writer"]
    Storage["File Storage<br/>CSV/JSON/PDF"]
    
    User -->|Executes Command| CLI
    CLI -->|Parses Arguments| Input
    Input -->|Reads Student Data| Calc
    Calc -->|Processes Grades| Output
    Output -->|Writes Results| Storage
    Storage -->|Saved Files| User
```

## Component Responsibilities

### CLI Interface
- Entry point for the application
- Handles command-line argument parsing
- Manages user input and validation
- Provides help and usage information

### Input Handler
- Reads student data from various file formats (CSV, JSON)
- Parses enrollment and grade records
- Validates input data integrity
- Prepares data for calculation

### Grade Calculator
- Core business logic for grade computation
- Implements grading algorithms and formulas
- Handles weighted scores and grade scales
- Manages different grading policies

### Output Handler
- Formats calculated results
- Generates output in multiple formats (CSV, JSON, PDF)
- Creates detailed grade reports
- Handles file writing operations

### File Storage
- Persists calculated grades to disk
- Maintains data in accessible formats
- Enables data portability

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Input as Input Handler
    participant Calc as Calculator
    participant Output
    participant FS as File System
    
    User->>CLI: Run grade-calculator command
    CLI->>Input: Parse input file path
    Input->>FS: Read student data
    FS-->>Input: Return file contents
    Input->>Calc: Send parsed data
    Calc->>Calc: Calculate grades
    Calc-->>Output: Return results
    Output->>FS: Write output file
    FS-->>Output: File created
    Output-->>CLI: Success status
    CLI-->>User: Display results
```

## Technology Stack

- **Language**: Python 3.x
- **Interface**: Command-line interface (CLI)
- **Data Formats**: CSV, JSON
- **File I/O**: Standard Python libraries (pathlib, csv, json)
- **Output**: Text-based reports, structured data files

## Key Features

- ✅ Calculate student grades from raw scores
- ✅ Support multiple input/output formats
- ✅ Command-line interface for easy automation
- ✅ Configurable grading scales
- ✅ Batch processing capabilities
- ✅ File-based persistence

## Getting Started

For usage instructions and examples, see the [README.md](README.md) file.
