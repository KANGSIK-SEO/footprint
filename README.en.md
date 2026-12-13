# Footprint (Mini Git)

> **A CLI version-control program that records and tracks file/change history (Provenance) based on a DAG (Directed Acyclic Graph), hashing, an inverted index, and self-implemented sorting algorithms**

---

## 1. Project Overview

**Footprint** is a CLI-based Mini Git implemented in pure Python to directly examine Git's core internal mechanics and its data-lineage (Provenance) tracking structure.

- **Core data structures:** Directed Acyclic Graph (DAG), hash map (`dict`), Inverted Index
- **Core algorithms:** Topological Sort (Kahn's Algorithm), undirected shortest-path search (BFS + lexicographic path selection), ancestor backtracking (BFS/DFS), self-implemented merge/quick/insertion sort, dynamic-programming (LCS) based file diff
- **Constraints strictly followed:**
  - No external graph libraries used
  - No use whatsoever of Python's built-in sorting API (`sorted()`, `list.sort()`, etc.)

---

## 2. How to Run

### Development Environment
- **Python 3.10 or higher** (no separate package installation needed, since only the standard library is used)

### Running the Program (REPL Mode)
```bash
python main.py
```

Once the prompt (`mini-git> `) appears, enter commands to execute them, and exit with `exit` or `quit`.

---

## 3. Supported Commands and Usage

Commands are case-insensitive (both `INIT` and `init` are accepted), and arguments containing spaces must be wrapped in double quotes (`"..."`).

| Category | Command Format | Description |
| :--- | :--- | :--- |
| **Repository/Branch** | `INIT <user_name>` | Initializes the repository, creates the `main` branch, sets `HEAD`, and sets the current author |
| | `BRANCH <branch_name>` | Creates a new branch pointing at the current commit (`HEAD`) |
| | `SWITCH <branch_name>` | Switches `HEAD` to the specified branch |
| | `COMMIT <message>` | Creates a new commit with the current `HEAD` as its parent, and updates the inverted index (author/keyword) |
| | `USER <user_name>` | Changes the current working user (`author`) |
| **Log/Exploration** | `LOG` | Prints commits in **topological sort** order, so that a parent commit is always printed before its child commit |
| | `LOG --sort-by=date\|author` | Prints commits sorted by date (`date`) or author (`author`), using a self-implemented merge sort |
| | `PATH <commit1> <commit2>` | Prints the shortest path when commit-parent edges are treated as undirected (ties are broken by choosing the lexicographically smallest `hash1->hash2->...` path; if no path exists, `No path`) |
| | `ANCESTORS <commit_hash>` | Prints every ancestor commit reachable from the given commit, without omission |
| **Search (Inverted Index)** | `SEARCH <keyword>` | Instantly looks up the list of commits containing the keyword, using the inverted index |
| | `SEARCH --author=<name>` | Instantly looks up the list of commits by a specific author, using the inverted index |
| **Bonus Features** | `MERGE <branch_name>` | Creates a merge commit whose parents (2 of them) are the current branch's `HEAD` and the target branch's `HEAD` |
| | `DIFF <file1> <file2>` | Compares two text files line by line (LCS algorithm) and prints added (`+`), removed (`-`), and common (` `) lines |
| | `BENCHMARK [n1 n2 ...]` | Compares execution time by input size for the self-implemented sorting algorithms (Merge Sort, Quick Sort, Insertion Sort) |
| **Exit/Help** | `HELP` / `EXIT` / `QUIT` | Prints help / exits the program |

### Standard Error Messages
- Wrong number/format of arguments: `Invalid args`
- Branch that doesn't exist: `Unknown branch: <name>`
- Commit that doesn't exist: `Unknown commit: <hash>`

---

## 4. Example Session

```text
mini-git> init "Alice"
Initialized repository.
Current branch: main
Current user: Alice

mini-git> commit "Initial commit"
[main a1b2c3] Initial commit

mini-git> branch feature
Created branch: feature

mini-git> switch feature
Switched to branch: feature

mini-git> commit "Add login feature"
[feature d4e5f6] Add login feature

mini-git> switch main
Switched to branch: main

mini-git> commit "Add payment feature"
[main g7h8i9] Add payment feature

mini-git> log
commit a1b2c3 (Alice, 2026-10-17 22:00:00)
Initial commit
commit d4e5f6 (Alice, 2026-10-17 22:01:00) [feature]
Add login feature
commit g7h8i9 (Alice, 2026-10-17 22:02:00) [main]
Add payment feature

mini-git> path d4e5f6 g7h8i9
Path: d4e5f6 -> a1b2c3 -> g7h8i9

mini-git> search "login"
Found 1 commit:

- d4e5f6: Add login feature

mini-git> merge feature
[main m9n8b7] Merge branch 'feature' into main (parents: g7h8i9, d4e5f6)

mini-git> ancestors m9n8b7
Ancestors of m9n8b7 (3):
- a1b2c3 (Alice, 2026-10-17 22:00:00): Initial commit
- d4e5f6 (Alice, 2026-10-17 22:01:00): Add login feature
- g7h8i9 (Alice, 2026-10-17 22:02:00): Add payment feature
```

---

## 5. Assignment Goals and Core Concepts (Architecture & Algorithm Analysis)

### ① Why Is Git's Commit Structure a DAG (Directed Acyclic Graph)?
- **Directed:** Every commit has a directed edge pointing to its **parent commit(s)** (`parents`) — the immediately preceding state it was derived from. (A normal commit has 1 parent, the initial commit has 0 parents, and a merge commit has 2 or more parents.)
- **Acyclic:** At the moment a new commit is created, **it can only reference commits that already exist in the past** as its parents, and once a commit is created, its hash and parent list are immutable. Because of this temporal causality, a cycle — where a future commit becomes the ancestor of a past commit — can never be formed.

```mermaid
graph LR
    A["a1b2c3 (Initial)"] --> B["d4e5f6 (feature)"]
    A --> C["g7h8i9 (main)"]
    B --> M["m9n8b7 (Merge)"]
    C --> M
```

### ② Topological Sort for "A Log Where Parents Are Printed First" (`LOG`)
- In a graph where branches diverge and merge, simply listing commits by creation time alone struggles to structurally express the parent-child precedence relationship.
- This implementation uses **Kahn's topological sort algorithm (based on in-degree)**:
  1. Each commit's number of parents (`len(commit.parents)`) is set as that commit's in-degree (`in_degree`).
  2. Root commits with `in_degree == 0` are enqueued and printed first.
  3. Each time a commit is printed, the `in_degree` of its child commits is decremented by 1, and only child commits whose `in_degree` has reached 0 (meaning all of their parents have been printed) are admitted into the candidate queue.
  4. This guarantees that not only ordinary commits, but also merge commits with 2 parents, are **printed only after both of their parent commits have been printed**.

### ③ Shortest Path Between Two Commits (`PATH`) and Ancestor Traversal (`ANCESTORS`)
- **Shortest-path search (`PATH <commit1> <commit2>`):**
  - By combining parent references (`parents`) and reverse child references (`children_map`), the graph is treated as an **undirected graph**, and **breadth-first search (BFS)** is performed.
  - Since every edge has weight 1, BFS guarantees the minimum number of edges (the shortest distance), with time complexity $O(V + E)$.
  - When multiple paths share the same shortest distance, all candidate paths at that shortest distance are collected, and the smallest one is chosen by comparing the `"hash1->hash2->..."` strings lexicographically using a self-implemented `Sorter.merge_sort`.
- **Ancestor traversal (`ANCESTORS <commit_hash>`):**
  - Starting from the target commit's `parents` list, BFS is performed in one direction only (`child -> parent`), removing duplicate visits with a `visited` set.
  - This collects every reachable ancestor commit without omission, with time complexity $O(V + E)$.

### ④ Comparing the Self-Implemented Sorting Algorithms (`Sorter`)
Three sorting algorithms were implemented from scratch without using Python's `sorted()` or `list.sort()`.

| Algorithm | Average Time Complexity | Worst-Case Time Complexity | Space Complexity | Stable? | Characteristics |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Merge Sort (`merge_sort`)** | $O(N \log N)$ | $O(N \log N)$ | $O(N)$ | **Stable** | Guarantees $O(N \log N)$ regardless of input data state, preserves the original order of equal elements (used by default for `LOG --sort-by`) |
| **Quick Sort (`quick_sort`)** | $O(N \log N)$ | $O(N^2)$ | $O(N)$ | **Unstable** | Applies 3-way partitioning (`less`, `equal`, `greater`) to optimize handling of duplicate keys |
| **Insertion Sort (`insertion_sort`)** | $O(N^2)$ | $O(N^2)$ | $O(1)$ | **Stable** | Low overhead on small or nearly sorted data |

### ⑤ How the Inverted Index Works and Its Time-Complexity Advantage
- **Limitation of full scan search:** With $N$ commits and an average message length of $L$, scanning every commit on each search takes **$O(N \cdot L)$** time per search.
- **Principle of the inverted index:**
  - At the moment a commit is created (`COMMIT`), its message is split on whitespace (`split`) and normalized to lowercase (`lower`) tokens, which are used as keys to pre-record entries in a `keyword_index[token] -> [commit_hash, ...]` hash table.
  - The author is likewise recorded in an `author_index[author.lower()] -> [commit_hash, ...]` hash table.
- **Time-complexity comparison:**
  - With the inverted index, even as the total number of commits $N$ grows into the hundreds of thousands, candidate commits can be retrieved instantly via a hash table lookup in **$O(1)$** time (with printing taking $O(K)$ when there are $K$ results).
