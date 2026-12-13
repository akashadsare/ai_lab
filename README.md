# Artificial Intelligence Laboratory (`PCC304COM`)

Python implementations extracted from the **Artificial Intelligence Laboratory Manual (AY 2026-27)**, Department of Computer Engineering, Sinhgad Institute of Technology, Lonavala.

All programs use only the Python standard library and have been verified with **Python 3.11**.

---

## Index of Assignments

### Part A — Intelligent Agents & Heuristic / Adversarial Search

| Sr. No | Title | Technique | File |
| :---: | :--- | :--- | :--- |
| 1 | Vacuum Cleaner World Agent | Simple Reflex Agent | [`assignment_01_vacuum_cleaner_reflex_agent.py`](assignment_01_vacuum_cleaner_reflex_agent.py) |
| 2 | Grid Navigation with Obstacles | Model-Based Intelligent Agent | [`assignment_02_model_based_agent.py`](assignment_02_model_based_agent.py) |
| 3 | 8-Puzzle Solver | A* Search (Manhattan Distance) | [`assignment_03_a_star_8_puzzle.py`](assignment_03_a_star_8_puzzle.py) |
| 4 | Two-Player Game Tree Evaluation | Adversarial Search with Alpha-Beta Pruning | [`assignment_04_alpha_beta_pruning.py`](assignment_04_alpha_beta_pruning.py) |

### Part B — Uninformed Search, CSP & Rule-Based Systems

| Sr. No | Title | Technique | File |
| :---: | :--- | :--- | :--- |
| 5 | Robot Path Planning on Grid | Breadth-First Search (BFS) | [`assignment_05_bfs_robot_path_planning.py`](assignment_05_bfs_robot_path_planning.py) |
| 6 | Water Jug Problem | Depth-First Search (DFS) | [`assignment_06_dfs_water_jug.py`](assignment_06_dfs_water_jug.py) |
| 7 | 8-Queens Problem | Backtracking Search (CSP) | [`assignment_07_backtracking_8_queens.py`](assignment_07_backtracking_8_queens.py) |
| 8 | Pattern-Matching Chatbot | Rule-Based Pattern Matching | [`assignment_08_rule_based_chatbot.py`](assignment_08_rule_based_chatbot.py) |

> **Note:** The manual's index also lists Part C Mini Projects (9. Medical Diagnosis System using forward/backward chaining, and 10. Rule-Based Recommendation System), which do not have sections or code included in the 38-page lab manual PDF.

---

## Getting Started

### Prerequisites

- Python 3.11+ (no external packages required; only `heapq` and `collections.deque` from the standard library are used).

### Running Any Assignment

Clone the repository and execute any script directly:

```bash
git clone https://github.com/akashadsare/ai_lab.git
cd ai_lab
python3.11 assignment_01_vacuum_cleaner_reflex_agent.py
```

---

## Assignment Details & Verified Outputs

### Assignment 1: Simple Reflex Agent (Vacuum Cleaner World)

- **File:** [`assignment_01_vacuum_cleaner_reflex_agent.py`](assignment_01_vacuum_cleaner_reflex_agent.py)
- **Aim:** Design and implement a simple reflex agent for the Vacuum Cleaner world and analyze its rational behavior in a given environment.
- **Concept:** Selects actions purely from the current percept `[Location, Status]` using condition-action rules (`Dirty -> Suck`, otherwise move between Room `A` and Room `B`) until both rooms are clean.

**Sample Output:**
```text
Agent is in Room A
Status of Room A: Dirty
Action: Suck
Action: Move Right
Agent is in Room B
Status of Room B: Dirty
Action: Suck

Both rooms are clean
Action: No-op
```

---

### Assignment 2: Model-Based Intelligent Agent (Grid Navigation)

- **File:** [`assignment_02_model_based_agent.py`](assignment_02_model_based_agent.py)
- **Aim:** Implement a model-based intelligent agent capable of navigating a grid environment with obstacles using internal state representation.
- **Concept:** Maintains an internal model consisting of `visited` cells, `known_obstacles`, current `position`, and `path`, selecting the unvisited valid neighbor with the smallest Manhattan distance to the goal.

**Sample Output:**
```text
(0, 0) -> DOWN -> (1, 0)
(1, 0) -> DOWN -> (2, 0)
(2, 0) -> DOWN -> (3, 0)
(3, 0) -> RIGHT -> (3, 1)
(3, 1) -> RIGHT -> (3, 2)
(3, 2) -> RIGHT -> (3, 3)
Goal reached!
Path: [(0, 0), (1, 0), (2, 0), (3, 0), (3, 1), (3, 2), (3, 3)]
Visited: {(0, 0), (3, 1), (2, 0), (3, 0), (1, 0), (3, 2)}
Obstacles: {(1, 1), (2, 1)}
```

---

### Assignment 3: A* Search for the 8-Puzzle Problem

- **File:** [`assignment_03_a_star_8_puzzle.py`](assignment_03_a_star_8_puzzle.py)
- **Aim:** Implement A* Search for the 8-puzzle problem.
- **Concept:** Uses a priority queue (`heapq`) ordered by `f(n) = g(n) + h(n)`, where `g(n)` is the path cost (number of moves) and `h(n)` is the Manhattan Distance heuristic summed across tiles `1..8`.

**Sample Output:**
```text
Solution found!
Moves: 2
Solution Path:

(1, 2, 3)
(4, 0, 6)
(7, 5, 8)

Move: DOWN
(1, 2, 3)
(4, 5, 6)
(7, 0, 8)

Move: RIGHT
(1, 2, 3)
(4, 5, 6)
(7, 8, 0)
```

---

### Assignment 4: Adversarial Search with Alpha-Beta Pruning

- **File:** [`assignment_04_alpha_beta_pruning.py`](assignment_04_alpha_beta_pruning.py)
- **Aim:** Implement Adversarial Search using the Alpha-Beta Pruning technique to determine the optimal move in a two-player game.
- **Concept:** Evaluates a nested minimax game tree while tracking `alpha` (best value for `MAX`) and `beta` (best value for `MIN`), pruning branches whenever `alpha >= beta`.

**Sample Output:**
```text
Pruning at MAX node
Pruning at MIN node

Optimal value: 5
```

---

### Assignment 5: Breadth-First Search (Robot Path Planning)

- **File:** [`assignment_05_bfs_robot_path_planning.py`](assignment_05_bfs_robot_path_planning.py)
- **Aim:** Implement Breadth-First Search (BFS) to solve a robot path-planning problem and find the shortest path from a starting position to a goal position.
- **Concept:** Uses a FIFO queue (`collections.deque`) and a `parent` map to explore grid cells level by level while avoiding obstacle cells (`1`), guaranteeing the shortest path on an unweighted grid.

**Sample Output:**
```text
Shortest Path:
[(0, 0), (0, 1), (1, 1), (2, 1), (2, 2), (2, 3)]
Path Length: 5
```

---

### Assignment 6: Depth-First Search (Water Jug Problem)

- **File:** [`assignment_06_dfs_water_jug.py`](assignment_06_dfs_water_jug.py)
- **Aim:** Implement Depth-First Search (DFS) to solve the Water Jug Problem and find a sequence of steps to obtain the required amount of water.
- **Concept:** Explores `(x, y)` jug states using an explicit stack and six transition operations (Fill A, Fill B, Empty A, Empty B, Pour A -> B, Pour B -> A) for capacities `(4, 3)` and target `2`.

**Sample Output:**
```text
Solution Path:
(0, 0)
(0, 3)
(3, 0)
(3, 3)
(4, 2)
```

---

### Assignment 7: Backtracking Search (8-Queens CSP)

- **File:** [`assignment_07_backtracking_8_queens.py`](assignment_07_backtracking_8_queens.py)
- **Aim:** Implement Backtracking Search to solve the 8-Queens Constraint Satisfaction Problem (CSP).
- **Concept:** Places one queen per row on an `8x8` board, checking column, upper-left diagonal, and upper-right diagonal safety before recursing, and backtracks when no safe column exists.

**Sample Output:**
```text
Solution:
[1, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 1, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 1]
[0, 0, 0, 0, 0, 1, 0, 0]
[0, 0, 1, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 1, 0]
[0, 1, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 1, 0, 0, 0, 0]
```

---

### Assignment 8: Simple Rule-Based Chatbot

- **File:** [`assignment_08_rule_based_chatbot.py`](assignment_08_rule_based_chatbot.py)
- **Aim:** Develop a simple chatbot using predefined rules and pattern matching in Python.
- **Concept:** Normalizes user input to lowercase and matches predefined keywords (`hello`/`hi`, `how are you`, `your name`/`who are you`, `help`, `thank`, `bye`/`exit`) with a fallback response.

**Sample Interactive Session:**
```text
Chatbot: Hello! I am a simple chatbot.
Chatbot: Type 'bye' to exit.
You: Hello
Chatbot: Hello! How can I help you?
You: What is your name?
Chatbot: I am a rule-based chatbot.
You: How are you?
Chatbot: I am fine. Thank you for asking!
You: Help
Chatbot: I can answer simple predefined questions.
You: Thank you
Chatbot: You're welcome!
You: Bye
Chatbot: Goodbye! Have a nice day.
```

---

## PDF Extraction Notes

Minor typographical syntax errors present in the source PDF were corrected so that every script runs cleanly without modification:

1. **Assignment 2 (`assignment_02_model_based_agent.py`)**: Added the missing colon (`:`) on `while self.position != self.goal:` (page 12 of the manual).
2. **Assignment 3 (`assignment_03_a_star_8_puzzle.py`)**: Added the missing newline before `a_star(start, goal)` after the closing `)` of `goal` (page 18 of the manual).
