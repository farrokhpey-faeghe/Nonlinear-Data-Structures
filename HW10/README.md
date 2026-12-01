# EECS 2510 – Homework 10
## Minimum Spanning Tree Using Kruskal’s Algorithm

**Course:** EECS 2510 – Non-Linear Data Structures  
**Semester:** Fall 2026  
**Instructor:** Dr. Kishwar Ahmed  
**Assignment:** Homework 10 – Minimum Spanning Tree  
**Assigned:** November 28, 2026  
**Due:** Friday, December 4, 2026, at 11:59 PM

---

## 1. Assignment Overview

In this assignment, students will implement **Kruskal’s Algorithm in C++** to compute a Minimum Spanning Tree (MST) of a connected, weighted, undirected graph.

The implementation must also include a **Disjoint-Set (Union-Find)** data structure to efficiently identify connected components and prevent cycles.

This assignment combines several important topics from the course:

- Graph representations
- Weighted and undirected graphs
- Minimum Spanning Trees
- Greedy algorithms
- Edge sorting
- Disjoint-Set data structures
- Path compression
- Union by rank
- File input and output in C++

The assignment is standalone. Students do not need to complete a separate Disjoint-Set assignment beforehand.

## 2. Learning Objectives

After completing this assignment, students should be able to:

1. Explain the properties of a Minimum Spanning Tree.
2. Interpret a weighted adjacency matrix.
3. Extract undirected edges without duplication.
4. Explain the greedy strategy used by Kruskal’s Algorithm.
5. Implement Disjoint-Set operations.
6. Use Find-Set and Union to identify connected components.
7. Prevent cycles when building a spanning tree.
8. Calculate the total weight of an MST.
9. Read graph data from a text file.
10. Test and validate a graph algorithm using different graph structures.

---

## 3. Graph Fundamentals

### 3.1 What Is a Graph?

A graph is a mathematical structure consisting of:

- **Vertices (nodes):** Objects or points in the graph.
- **Edges:** Connections between pairs of vertices.

A graph is commonly represented as:

G = (V, E)

Where:

- V is the set of vertices.
- E is the set of edges.

### 3.2 Undirected Graph

In an undirected graph, edges have no direction.

An edge connecting A and B can be traversed in either direction.

Therefore, the connection A–B is equivalent to B–A.

For this assignment, every edge must be treated as an undirected connection.

### 3.3 Weighted Graph

A weighted graph assigns a numerical value to each edge.

The weight may represent:

- Distance
- Cost
- Time
- Resource usage

In this assignment, all existing edges have **positive integer weights**.

### 3.4 Connected Graph

A graph is connected if every vertex can be reached from every other vertex through some path.

The assignment guarantees that the input graph is connected.

This means a Minimum Spanning Tree always exists.

---

## 4. Understanding a Minimum Spanning Tree

A **Spanning Tree** of a connected, undirected graph is a subgraph that:

1. Includes every vertex.
2. Is connected.
3. Contains no cycles.
4. Has exactly N − 1 edges, where N is the number of vertices.

A **Minimum Spanning Tree** is a spanning tree with the smallest possible sum of edge weights.

### Important Properties

For a connected graph containing N vertices:

- The MST contains all N vertices.
- The MST contains exactly N − 1 edges.
- The MST does not contain cycles.
- The total edge weight is minimized.
- An MST is not necessarily unique.

If multiple spanning trees have the same minimum total weight, more than one valid MST may exist.

### MST vs. Shortest Path

A Minimum Spanning Tree is not the same as a shortest-path tree.

**Minimum Spanning Tree:**

Minimizes the total weight needed to connect all vertices.

**Shortest Path:**

Minimizes the distance between a particular source vertex and another vertex.

This distinction is important when choosing an appropriate graph algorithm.

---

## 5. Introduction to Kruskal’s Algorithm

Kruskal’s Algorithm is a greedy algorithm for constructing a Minimum Spanning Tree.

A greedy algorithm makes a locally optimal decision at each step.

Kruskal’s Algorithm repeatedly considers the smallest available edge that does not create a cycle.

### Conceptual Workflow

1. Collect all edges from the graph.
2. Sort the edges in nondecreasing order of weight.
3. Initially, treat each vertex as a separate connected component.
4. Examine the edges in sorted order.
5. Determine whether the two endpoints belong to different components.
6. If they belong to different components, select the edge and merge those components.
7. Otherwise, skip the edge because it would create a cycle.
8. Continue until N − 1 edges have been selected.

The algorithm does not need to examine every remaining edge once a complete MST has been constructed.

### Why Sort the Edges?

Sorting allows Kruskal’s Algorithm to consider lower-weight edges before higher-weight edges.

For this assignment, students may use the C++ Standard Library function `std::sort`.

Students are not required to implement a separate sorting algorithm or a min-heap.

### Why Does Kruskal Need Cycle Detection?

A spanning tree must not contain cycles.

If two vertices are already connected through previously selected edges, adding another edge between them creates a cycle.

Kruskal uses the Disjoint-Set data structure to efficiently detect this situation.

---

## 6. Disjoint-Set (Union-Find)

A Disjoint-Set data structure maintains a collection of non-overlapping sets.

Each set represents a connected component.

Initially, every vertex belongs to its own set.

As edges are selected, components are merged.

The required operations are:

- Make-Set
- Find-Set
- Union

### 6.1 Make-Set(x)

Make-Set initializes a new set containing only vertex x.

At initialization:

- Each vertex is its own representative.
- Each vertex is its own parent.
- Its rank is initialized to zero when using union by rank.

Conceptually:

`parent[x] = x`

`rank[x] = 0`

The parent and rank values can be stored using arrays or suitable STL containers.

### 6.2 Find-Set(x)

Find-Set determines which connected component contains vertex x.

Each set has a representative, usually called its root.

Two vertices belong to the same connected component when they have the same representative.

Find-Set is therefore used to determine whether adding an edge would create a cycle.

### 6.3 Path Compression

Path compression is an optimization for Find-Set.

When searching for a representative, the data structure may follow multiple parent links.

Path compression updates the parent pointers of visited vertices so that they point directly to the root.

This reduces the length of future searches.

### 6.4 Union(x, y)

Union merges the sets containing vertices x and y.

Before merging:

1. Determine the representative of x.
2. Determine the representative of y.
3. Check whether the representatives differ.
4. If they differ, merge the two sets.
5. If they are already equal, do not modify the structure.

### 6.5 Union by Rank

Union by rank helps keep the internal tree structure shallow.

Each root maintains a rank used to guide merging.

The general rules are:

- Attach the lower-rank root beneath the higher-rank root.
- If both roots have equal ranks, select either root as the new parent.
- Increase the selected root's rank by one when equal-rank roots are merged.
- Do not change ranks when both elements are already in the same set.

Path compression and union by rank improve the efficiency of Disjoint-Set operations.

### 6.6 Role of Disjoint-Set in Kruskal

For each candidate edge:

- Different representatives indicate that the endpoints are currently in separate components.
- Equal representatives indicate that the endpoints are already connected.

Only edges connecting different components should be added to the MST.

After accepting such an edge, its endpoint components must be merged.

---

## 7. Input File Requirements

The program must read graph data from a file named:

`input.txt`

### 7.1 Input Structure

The file has three sections.

**Section 1: Number of vertices**

The first line contains an integer N.

N represents the number of vertices in the graph.

**Section 2: Vertex names**

The following N lines contain vertex names.

Each name:

- Is unique.
- Contains one or two characters.
- Identifies one vertex.

**Section 3: Weighted adjacency matrix**

The following N lines contain the adjacency matrix.

Each row contains N space-separated integers.

### 7.2 Adjacency Matrix Rules

For an adjacency matrix M:

`M[i][j]`

represents the weight of an edge between vertices i and j.

The following rules apply:

| Matrix Value | Meaning |
|---|---|
| Positive integer | An edge exists with the specified weight |
| 0 | No edge exists |
| M[i][j] = M[j][i] | The graph is undirected |
| M[i][i] = 0 | No self-loop exists |

### 7.3 Symmetric Matrix

Because the graph is undirected, its adjacency matrix is symmetric.

This means:

`M[i][j] = M[j][i]`

An edge between vertices A and B appears twice in the complete matrix:

- At the entry representing A to B
- At the entry representing B to A

However, both entries describe the same undirected edge.

Students must avoid inserting this edge twice.

### 7.4 Avoiding Duplicate Edges

One recommended approach is to process only the upper triangular portion of the matrix.

For vertex indices i and j, consider entries satisfying:

`i < j`

This ensures each undirected edge is represented only once.

Students should also ignore zero entries because zero indicates the absence of an edge.

---

## 8. Suggested C++ Program Organization

Students are responsible for designing and implementing their own program.

The following organization is suggested for clarity and maintainability.

### 8.1 Graph Input

Create a section responsible for:

- Opening `input.txt`
- Reading the number of vertices
- Reading the vertex names
- Reading the adjacency matrix
- Identifying the existing edges

C++ file-handling concepts that may be useful include:

- `ifstream`
- File opening
- Stream extraction
- Input validation

### 8.2 Edge Representation

Each edge should contain enough information to identify:

- Its first endpoint
- Its second endpoint
- Its weight

Students may define an appropriate structure or class to store this information.

Vertex indices can be used internally, while vertex names can be retained for output.

### 8.3 Edge Collection

After reading the adjacency matrix:

- Examine each relevant matrix position.
- Identify edges with positive weights.
- Avoid duplicate undirected edges.
- Store the extracted edges in a container.

A `vector` is an acceptable option.

### 8.4 Edge Sorting

Sort the collected edges in nondecreasing order of weight.

The sorting operation should compare edge weights.

For equal-weight edges, the assignment does not specify a required tie-breaking rule.

Different valid edge orders may therefore produce different valid MSTs when multiple MSTs exist.

### 8.5 Disjoint-Set Management

Maintain the necessary information for:

- Parent relationships
- Rank values
- Component representatives
- Component merging

Students may organize these operations as separate functions or within a class.

### 8.6 MST Construction

The MST construction section should coordinate:

- Sorted edge processing
- Find-Set operations
- Cycle avoidance
- Union operations
- Selected edge tracking
- Total weight calculation
- Termination after N − 1 accepted edges

### 8.7 Output

After constructing the MST, display:

1. The accepted edges.
2. Their corresponding weights.
3. The total MST weight.

The output should follow the format demonstrated in the assignment.

---

## 9. Understanding the Expected Output

The assignment uses the following structure:

`Edges in the MST:`

`<vertex> - <vertex>: <weight>`

`Total weight: <sum>`

The placeholders represent actual vertex names, edge weights, and the calculated total.

Students must print the selected MST edges, not all original graph edges.

### Output Considerations

- Use the original vertex names.
- Display the weight of each selected edge.
- Maintain a running total or calculate the total from the selected edges.
- Print the total after all MST edges.
- Ensure that exactly N − 1 edges are selected.

The examples in the assignment illustrate the required presentation format.

---

## 10. Recommended Implementation Workflow

Students are encouraged to build their programs incrementally.

### Phase 1: Read the Input

Begin by reading the graph information from `input.txt`.

Verify that:

- N is interpreted correctly.
- All vertex names are stored.
- The matrix dimensions are correct.
- Matrix values correspond to the input.

### Phase 2: Extract the Edges

Convert the matrix representation into an edge collection.

Check that:

- Each undirected edge appears once.
- Zero entries are ignored.
- Endpoint information is correct.
- Edge weights are preserved.

### Phase 3: Sort the Edges

Use an appropriate comparator to order edges by nondecreasing weight.

Review the order before implementing MST construction.

### Phase 4: Implement Disjoint-Set

Implement and test:

- Make-Set
- Find-Set
- Union

Ensure that component merging behaves correctly.

### Phase 5: Integrate Kruskal’s Algorithm

Use the sorted edges and Disjoint-Set operations to construct the MST.

Remember that selecting an edge and merging its endpoint components are related but distinct operations.

### Phase 6: Generate the Output

Display the selected edges and calculate the total weight.

### Phase 7: Validate

Test the implementation using several connected graphs.

Compare program results with manually verified MSTs.

---

## 11. Compiling and Running the Program

The required source filename is:

`KruskalMST.cpp`

### 11.1 Compile with g++

Open a terminal in the directory containing the C++ source file.

Compile using:

```bash
g++ -std=c++17 -Wall -Wextra KruskalMST.cpp -o KruskalMST
```

The assignment does not require C++17 specifically; this is a suggested compilation command.

### 11.2 Run on macOS or Linux

```bash
./KruskalMST
```

### 11.3 Run on Windows

Using an appropriate g++ installation:

```bash
g++ -std=c++17 -Wall -Wextra KruskalMST.cpp -o KruskalMST.exe
```

Then run:

```bash
.\KruskalMST.exe
```

### 11.4 Input File Location

The program reads `input.txt` using its specified relative filename.

For a typical setup, keep the input file in the working directory where the program is executed.

For example:

```text
Homework10/
├── KruskalMST.cpp
└── input.txt
```

If the program cannot open the input file, verify the current working directory and filename.

---

## 12. Testing and Validation

Testing is an essential part of this assignment.

The instructor will also evaluate the submitted program using a separately prepared graph.

Therefore, students should not design a solution that works only for the sample input.

### 12.1 Recommended Test Categories

| Test Category | What to Verify |
|---|---|
| Small connected graph | Basic MST construction |
| Graph with cycles | Cycle detection and rejection |
| Graph with a unique MST | Correct selection and total weight |
| Graph with equal edge weights | Correct handling of ties |
| Graph with several components during processing | Correct component merging |
| Larger connected graph | General behavior beyond small examples |

All testing inputs should follow the assignment's stated graph constraints.

### 12.2 Manual Verification

For each test graph:

1. Draw the graph or examine its adjacency matrix.
2. Identify the relevant edges and weights.
3. Determine an MST manually.
4. Calculate its total weight.
5. Run the program.
6. Compare the calculated total.
7. Check the number of selected edges.
8. Verify that the selected edges connect all vertices without cycles.

### 12.3 Important Validation Conditions

A correct MST must satisfy all of the following:

- Every original vertex is included.
- Exactly N − 1 edges are selected.
- No cycles exist.
- All vertices are connected.
- The total edge weight is minimum.

Checking only the number of selected edges is insufficient to establish complete correctness.

### 12.4 Multiple Valid MSTs

If the graph contains equal-weight edges, multiple minimum spanning trees may exist.

Two correct implementations may produce different edge selections while obtaining the same minimum total weight.

Therefore, validation should account for the possibility of multiple valid MSTs rather than relying only on exact edge-by-edge output comparison.

---

## 13. Common Implementation Mistakes

### 13.1 Processing Both Halves of the Matrix

**Issue:** The same undirected edge is inserted twice.

**Cause:** Both M[i][j] and M[j][i] are processed.

**Recommendation:** Extract each undirected edge only once, such as by considering entries with i < j.

### 13.2 Treating Zero as an Edge

**Issue:** The program incorrectly includes nonexistent edges.

**Cause:** A matrix value of zero is interpreted as an edge with weight zero.

**Recommendation:** Remember that zero indicates no edge in this assignment.

### 13.3 Sorting by the Wrong Attribute

**Issue:** Edges are not examined in the required weight order.

**Cause:** Sorting is based on endpoint identifiers instead of edge weights.

**Recommendation:** Confirm that edge comparison uses the weight field.

### 13.4 Skipping Cycle Detection

**Issue:** The selected edges may form a cycle.

**Cause:** Edges are added based only on their weights.

**Recommendation:** Check the component representatives before accepting an edge.

### 13.5 Incorrect Union Behavior

**Issue:** Connected components are not maintained correctly.

**Possible causes:**

- Merging the wrong representatives
- Incorrect parent updates
- Incorrect rank updates
- Changing ranks when the vertices are already in the same set

**Recommendation:** Test Disjoint-Set operations independently.

### 13.6 Incorrect Termination

**Issue:** The program continues selecting edges after the MST is complete.

**Recommendation:** Stop after exactly N − 1 edges have been accepted.

### 13.7 Incorrect Total Weight

**Issue:** The reported total does not equal the weight of the selected MST.

**Recommendation:** Include only accepted edges in the total.

### 13.8 Hardcoded Sample Data

**Issue:** The program works for the example but fails on another graph.

**Recommendation:** Read all graph information from `input.txt` and support different valid graph sizes and vertex names.

### 13.9 File Reading Problems

**Issue:** The program cannot access the input file.

**Recommendation:** Verify the filename, path, working directory, and file-opening logic.

---

## 14. Time Complexity

Understanding the efficiency of Kruskal’s Algorithm is useful for analyzing its design.

Let:

- V = number of vertices
- E = number of edges

### 14.1 Edge Sorting

Sorting E edges using a comparison-based sorting algorithm requires:

**O(E log E)** time.

### 14.2 Disjoint-Set Operations

With path compression and union by rank, a sequence of Disjoint-Set operations has near-constant amortized cost per operation.

The standard amortized bound is:

**O(α(V))** per operation,

where α is the inverse Ackermann function.

### 14.3 Kruskal’s Algorithm

The resulting complexity for the edge-based portion of Kruskal’s Algorithm is:

**O(E log E + E α(V))**

This is commonly simplified to:

**O(E log E)**.

### 14.4 Adjacency Matrix Processing

This assignment begins with an N × N adjacency matrix.

Examining the matrix requires:

**O(V²)** time.

Consequently, the overall implementation must account for both matrix processing and edge sorting:

**O(V² + E log E)**.

This is supplementary algorithm-analysis guidance, not an additional implementation requirement.

---

## 15. Debugging Recommendations

Students should debug each component separately instead of testing only the complete program.

### Input Debugging

Check that vertex names and matrix values are read correctly.

### Edge Debugging

Temporarily inspect the extracted edge list.

Verify that no undirected edge appears twice.

### Sorting Debugging

Check whether the candidate edges are considered in nondecreasing weight order.

### Disjoint-Set Debugging

Inspect parent relationships and representatives during development.

Confirm that Union actually merges different components.

### MST Debugging

Check that:

- Accepted edges connect different components.
- Rejected edges would connect vertices already in the same component.
- The accepted edge count increases only when an edge is selected.
- The total weight changes only after an edge is accepted.

Temporary debugging statements should not interfere with the required final output.

---

## 16. Frequently Asked Questions

### Q1. Do I need to implement a sorting algorithm?

No. The assignment explicitly permits using `std::sort`.

### Q2. Do I need to implement a min-heap?

No. A separate min-heap implementation is not required.

### Q3. Do I need to finish another Disjoint-Set assignment first?

No. This assignment is standalone.

### Q4. Can I use `vector` and `string`?

Yes. The assignment permits C++ STL containers such as `vector` and `string`.

### Q5. Do I need to store both directions of an undirected edge?

No. Each undirected edge should be represented once.

### Q6. Can an edge have weight zero?

No. In this assignment, zero indicates that an edge does not exist.

### Q7. Are negative edge weights allowed?

No. The assignment specifies positive integer weights for existing edges.

### Q8. Do I need to handle disconnected graphs?

No. The input is guaranteed to be connected.

### Q9. How many edges must the MST contain?

For a graph with N vertices, a spanning tree contains exactly N − 1 edges.

### Q10. Can two different MSTs have the same total weight?

Yes. A graph may have multiple valid Minimum Spanning Trees.

### Q11. Can I use an adjacency list instead of a matrix?

The required input format is an adjacency matrix. Students may use an appropriate internal edge representation after reading it, provided the program follows the assignment requirements.

### Q12. Why is Disjoint-Set necessary?

Disjoint-Set efficiently tracks connected components, allowing Kruskal’s Algorithm to reject edges that would create cycles.

### Q13. Does Find-Set return a shortest path?

No. Find-Set returns the representative of a connected component. It is not a shortest-path algorithm.

### Q14. What should the program print?

The selected MST edges, their weights, and the total MST weight, using the format shown in the assignment.

### Q15. Will the program be tested with other input data?

Yes. The instructor states that a separately prepared graph will be used for testing.

---

## 17. Submission Requirements

Submit the C++ source file using the exact filename:

`KruskalMST.cpp`

Before submitting, confirm that:

- [ ] The source file is named correctly.
- [ ] The program reads `input.txt`.
- [ ] Vertex names are handled correctly.
- [ ] The adjacency matrix is interpreted correctly.
- [ ] Each undirected edge is stored once.
- [ ] Candidate edges are sorted by weight.
- [ ] Make-Set is implemented.
- [ ] Find-Set is implemented.
- [ ] Union is implemented.
- [ ] Cycle-producing edges are rejected.
- [ ] The resulting MST contains N − 1 edges.
- [ ] The selected edges and weights are printed.
- [ ] The total MST weight is correct.
- [ ] The program works with multiple valid input graphs.
- [ ] The program compiles successfully.

**Deadline:** Friday, December 4, 2026, at 11:59 PM.

---

## 18. Permitted Resources

According to the assignment instructions, students may use:

- The CLRS textbook
- Class lecture slides
- Pseudocode or code from these permitted course references
- The C++ Standard Library facilities explicitly allowed by the assignment

**No other external sources are allowed under the assignment's reference policy.**

This README provides explanatory TA guidance and does not contain the completed homework implementation.

---

## 19. Final Notes from the TA

This assignment focuses on understanding how greedy graph algorithms interact with an efficient connected-component data structure.

Students should pay particular attention to the relationship between the following concepts:

**Edge ordering → Component identification → Cycle prevention → Component merging → MST construction**

A recommended learning strategy is to understand and test each component independently before integrating it into the final program.

The goal is not simply to generate a list of edges. Students should understand why each selected edge is valid and how the Disjoint-Set structure helps preserve the properties of a spanning tree.

**Good luck with Homework 10!**
