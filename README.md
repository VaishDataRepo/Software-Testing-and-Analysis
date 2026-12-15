# Software Testing & Analysis

## Model-Based and Multiple-Condition Testing of a Vending Machine

![Language](https://img.shields.io/badge/Language-Java-orange)
![Test Sequences](https://img.shields.io/badge/Test_Sequences-43-blue)
![Testing](https://img.shields.io/badge/Testing-Model_Based-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview

An academic software testing project completed as part
of the Master of Science in Computer Science program
at Illinois Institute of Technology.

The project applies model-based testing and
multiple-condition testing to evaluate the behavior
of a Java-based vending machine system under
different operational conditions.

The testing process examines valid transactions,
invalid inputs, event sequences, system states,
and interactions between multiple conditions.

## Project Highlights

| Component | Details |
|---|---|
| Programming Language | Java |
| Testing Approaches | Model-Based and Multiple-Condition Testing |
| Documented Test Sequences | 43 |
| System Under Test | Coffee Vending Machine |
| Test Driver | Java-based |
| Project Documentation | Available |
| Executable Implementation | Available |

## Project Objectives

- Evaluate software behavior against system requirements.
- Apply model-based software testing techniques.
- Design test sequences involving multiple conditions.
- Examine valid and invalid operational scenarios.
- Evaluate interactions between system events.
- Document the testing methodology and implementation.

## System Under Test

The vending machine supports operations involving
product pricing, cup inventory, coin insertion,
product selection, sugar selection, transaction
cancellation, and disposal.

### System Operations

| Operation | Description |
|---|---|
| SetPrice | Configure the product price |
| InsertSmallCups | Replenish small cups |
| InsertLargeCups | Replenish large cups |
| Coin | Insert payment |
| SmallCup | Select a small cup |
| LargeCup | Select a large cup |
| Sugar | Select sugar |
| Coffee | Request coffee |
| Cancel | Cancel a transaction |
| Dispose | Execute the disposal operation |

## Testing Methodology

### Model-Based Testing

Model-based testing evaluates software behavior
using representations of system states, events,
conditions, and transitions.

The project examines sequences of operations
rather than treating every operation independently.

### Multiple-Condition Testing

Multiple-condition testing examines software
behavior under different combinations of conditions.

The test sequences include variations involving:

- Product pricing
- Cup availability
- Coin insertion
- Product selection
- Transaction cancellation
- Invalid input values
- Repeated operations
- Different event orderings

## Testing Workflow

```mermaid
flowchart TD
    A[System Requirements] --> B[System Behavior Analysis]
    B --> C[Model-Based Testing]
    B --> D[Multiple-Condition Testing]
    C --> E[Test Sequence Design]
    D --> E
    E --> F[Java Test Driver]
    F --> G[Vending Machine Implementation]
    G --> H[Behavior Evaluation]
    H --> I[Results and Documentation]
```

## Test Suite

The project includes 43 documented test sequences
covering different combinations of vending machine
operations.

### Representative Test Scenarios

| Scenario | Testing Focus |
|---|---|
| Valid purchase sequence | Normal system operation |
| Insufficient cup inventory | Resource availability |
| Repeated coin insertion | Payment handling |
| Transaction cancellation | Cancellation behavior |
| Price modification | Configuration changes |
| Zero or negative input values | Invalid input handling |
| Repeated product selection | Event interaction |
| Different operation sequences | State-dependent behavior |

### Example Test Sequence

    SetPrice 20
    InsertLargeCups 3
    Coin
    Coin
    LargeCup
    Coffee
    Dispose

This sequence illustrates the combination of pricing,
inventory preparation, payment, product selection,
and vending machine operations.

## Implementation

The original project contains:

- VendingMachine.java
- TestDriver.java
- TS.txt containing 43 test sequences
- Console.jar executable
- Detailed project description
- Academic project report

## Original Project Files

The original implementation, test suite, executable,
and project documentation are available in the
[Software Testing Project](https://github.com/VaishDataRepo/Projects/tree/main/4.%20Vending%20Machine%20Testing%20Using%20Model-Based%20and%20Multiple-Condition).

## Technical Skills

| Category | Skills |
|---|---|
| Programming | Java |
| Software Testing | Model-Based Testing |
| Testing Techniques | Multiple-Condition Testing |
| Test Design | Test Sequences, Scenario-Based Testing |
| System Evaluation | Behavioral Analysis |
| Software Quality | Validation and Verification |
| Documentation | Technical and Academic Reporting |

## Key Learnings

- Understanding software behavior across multiple
  system states and operational conditions.
- Designing structured test sequences.
- Evaluating interactions between system operations.
- Examining valid and invalid input scenarios.
- Applying systematic software testing methodologies.
- Documenting testing approaches and observations.

## Project Status

Completed graduate-level academic project.

This repository provides a structured overview of
the completed work. The original implementation
and supporting documentation remain available
in the existing Projects repository.

## Author

**Vaishnavi Prasanna Shetty**

MS in Computer Science
Illinois Institute of Technology, Chicago

Data Engineer | Analytics & Applied AI | Information Systems

[LinkedIn](https://www.linkedin.com/in/vaishnavi-shetty-csgrad/) |
[GitHub](https://github.com/VaishDataRepo)
