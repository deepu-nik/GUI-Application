# DAA Mini Projects — Java Swing

A collection of two small Java Swing applications created to practise **Design and Analysis of Algorithms (DAA)** concepts through interactive examples.

## Projects

| Project | Problem | Algorithm |
|---|---|---|
| [MessMate](./MessMate/README.md) | Assign students to college mess service slots while maximizing the number served | Maximum Bipartite Matching (augmenting-path DFS / Kuhn's algorithm) |
| [TripWise](./TripWise/README.md) | Select tourist attractions within both a time limit and a budget | Two-constraint 0/1 Knapsack using Dynamic Programming |

## Repository structure

```text
GUI-Application/
├── MessMate/
│   ├── src/
│   ├── tests/
│   └── README.md
├── TripWise/
│   ├── src/
│   ├── tests/
│   └── README.md
└── README.md
```

Each project has its own README with the problem model, assumptions, algorithm explanation, complexity discussion, compile/run commands, and test instructions.

## Requirements

- JDK 8 or later
- Java Swing (included with the JDK)
- No third-party libraries or build tools required

## Run a project

For **MessMate**:

```bash
cd MessMate
javac -d out src/MessMate.java
java -cp out MessMate
```

For **TripWise**:

```bash
cd TripWise
javac -d out src/TripWise.java
java -cp out TripWise
```

See the individual project READMEs for test commands and the assumptions used by each algorithm.

## Learning focus

These are educational mini-projects, not production scheduling or travel-planning systems. They demonstrate how algorithmic models can be translated into working desktop applications, and how assumptions affect the problems being solved.
