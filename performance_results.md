# Maze Solver Performance Analysis

# Testing Environment
- Computer:
- Processor:
- CPU cores:
- RAM:
- Operating system:
- Java version:
- Editor: VS Code
- Profiler: VisualVM
- Memory measurement tool: /usr/bin/time -l
- Maze size: 2000
- Random seed: 42
- JVM settings: Default

# Part 1 - Baseline Performance Results
The original MazeSolver program was tested using
a maze size of 2000 and a random seed of 42.
Each run was performed in a separate JVM using
default settings without a profiler.

Run 1:
- Generation time: 3707.072 ms
- Solving time: 3775.544 ms
- Total time: 7482.615 ms
- GC time: 842 ms
- GC collections: 28
- Peak RSS: 741.63 MiB
- Cells explored: 3999998
- Path length: 5110

Run 2:
- Generation time: 3263.557 ms
- Solving time: 2207.282 ms
- Total time: 5470.838 ms
- GC time: 423 ms
- GC collections: 28
- Peak RSS: 777.48 MiB
- Cells explored: 3999998
- Path length: 5110

Run 3:
- Generation time: 3238.972 ms
- Solving time: 2634.751 ms
- Total time: 5873.723 ms
- GC time: 488 ms
- GC collections: 29
- Peak RSS: 739.69 MiB
- Cells explored: 3999998
- Path length: 5110

Median Results:
- Generation time: 3263.557 ms
- Solving time: 2634.751 ms
- Total time: 5873.723 ms
- GC time: 488 ms
- GC collections: 28
- Peak RSS: 741.63 MiB
- Cells explored: 3999998
- Path length: 5110

# Part 2 - Profiling Analysis
I used Java Flight Recorder (JFR) and VisualVM to profile
the original MazeSolver program. I used a maze size of
2000 and a seed of 42.

# CPU Results
- generate(): 3282 ms (51.7%)
- solve(): 2924 ms (46.1%)
- carveMaze(): 3056 ms (48.2%)
- HashSet.add() in carveMaze(): 695 ms
- HashSet.contains(): 609 ms
- Direction.values(): 674 ms
- HashSet.add() in solve(): 1053 ms
- HashMap.put(): 604 ms
- findReachableNeighbors(): 880 ms

Most of the CPU time was spent generating and solving
the maze. I noticed that HashSet, HashMap, and
Direction.values() took up a good amount of CPU time.

![CPU Results](profiling/baseline_cpu.png)

### Optimization 1 - Replace HashSet with a boolean array
The profiler showed that HashSet.add() and
HashSet.contains() took a combined 1304 ms during maze
generation. I also found HashMap node allocations
coming from HashSet.add() on line 142.

Since the maze has a fixed size, I can use a boolean
array to keep track of visited cells instead of using
a HashSet. This should reduce memory usage and the
time spent hashing.

![HashSet Allocations](profiling/baseline_memory_hashset.png)

### Optimization 2 - Reuse the direction array
Direction.values() took 674 ms during maze generation.
The memory profiling results also showed repeated
direction array allocations on line 127.

Instead of creating a new array every time, I can
reuse the same direction array. This should reduce
unnecessary memory allocations without changing the
direction order.

![Direction Allocations](profiling/baseline_memory_directions.png)

### Optimization 3 - Replace BFS HashSet and HashMap
During maze solving, HashSet.add() took 1053 ms and
HashMap.put() took 604 ms. I also found HashMap node
allocations coming from solve() on line 199.

I can replace these data structures with arrays to
keep track of visited cells and previous cells. This
should reduce memory usage and improve performance
while keeping the BFS algorithm the same.

![BFS Allocations](profiling/baseline_memory_bfs.png)

### Garbage Collection Results
G1New:
- Count: 19
- Longest pause: 56.9 ms
- Total pause time: 501 ms

G1Old:
- Count: 5
- Longest pause: 1.28 ms
- Total pause time: 4.49 ms

Total GC count: 24
Total GC pause time: approximately 505.49 ms

Most of the garbage collection pause time came from
G1New. I expect that reducing unnecessary object
allocations will help reduce garbage collection.

![Garbage Collection](profiling/baseline_gc.png)

The profiling results were collected separately from
the three baseline performance runs.

# Part 3 - Optimizations

# Optimization 1 - DFS Boolean Array
I replaced the HashSet in carveMaze() with a
two-dimensional boolean array to track visited cells.
I kept the original maze generation algorithm and
direction order the same.

Correctness tests:

- 10 7: 97 cells explored, path length 54 - Passed
- 100 123: 9985 cells explored, path length 242 - Passed
- 500 42: 249979 cells explored, path length 1314 - Passed
- 2000 42: 3999998 cells explored, path length 5110 - Passed

All four tests matched the original baseline results.

# Performance Results
Maze size: 2000
Random seed: 42

Run 1:
- Generation time: 1084.764 ms
- Solving time: 2690.097 ms
- Total time: 3774.861 ms
- GC time: 343 ms
- GC collections: 24
- Peak RSS: 833.34 MiB
- Cells explored: 3999998
- Path length: 5110

Run 2:
- Generation time: 1077.667 ms
- Solving time: 2663.087 ms
- Total time: 3740.754 ms
- GC time: 252 ms
- GC collections: 23
- Peak RSS: 802.03 MiB
- Cells explored: 3999998
- Path length: 5110

Run 3:
- Generation time: 1036.574 ms
- Solving time: 2528.817 ms
- Total time: 3565.391 ms
- GC time: 292 ms
- GC collections: 24
- Peak RSS: 741.95 MiB
- Cells explored: 3999998
- Path length: 5110

Median Results:
- Generation time: 1077.667 ms
- Solving time: 2663.087 ms
- Total time: 3740.754 ms
- GC time: 292 ms
- GC collections: 24
- Peak RSS: 802.03 MiB

All three runs produced the same number of cells
explored and the same path length as the baseline.
Replacing the HashSet with a boolean array removed
the need for hashing when tracking visited cells
during maze generation.

# Comparison to Baseline
- Generation time decreased by 66.98%.
- Solving time increased by 1.08%.
- Total execution time decreased by 36.31%.
- GC time decreased by 40.16%.
- GC collections decreased by 14.29%.
- Peak RSS increased by 8.15%.
- Overall speedup: 1.57x.

Replacing the HashSet with a boolean array made
maze generation much faster. The total execution
time went from 5873.723 ms to 3740.754 ms.

Garbage collection time also decreased, but peak
memory usage increased slightly. This could be
related to how the JVM manages and allocates memory.

Overall, this optimization improved performance
without changing the correctness of the program.