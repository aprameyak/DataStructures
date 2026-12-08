# DataStructures

Core data structures implemented in Java, each with a Swing visualizer.

## Overview

DataStructures implements classic data structures from scratch and pairs them with graphical visualizers, so insertions, deletions and traversals can be watched in a window instead of read from terminal output.

## Features

- 13 data structures: Graph, Singly Linked List, Doubly Linked List, ArrayList, Binary Tree, AVL Tree, Red-Black Tree, Queue, Stack, Map, Set, Max Heap and Min Heap
- Swing visualizers for binary trees, heaps, linked lists, queues and stacks
- Insertion, deletion and traversal for each structure
- Controller and view classes separate the data structure logic from rendering

## Tech Stack

- **Language:** Java
- **Framework:** Java AWT and Swing
- **Tools:** Maven

## Architecture

A Maven project in `DataStructureVisualization/`. The implementations are in `com.example.datastructures`, the visualizers and their controllers and views sit beside them, and `Main.java` starts the application.

## Getting Started

### Prerequisites

- A JDK
- Maven

### Installation

```sh
git clone https://github.com/aprameyak/DataStructures.git
cd DataStructures
cd DataStructureVisualization
mvn compile
```

### Usage

Run `com.example.Main` from your IDE, or with Maven if you add the exec plugin.

## License

MIT. See [LICENSE](LICENSE).
