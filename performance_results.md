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

# Optimization 2 - Reuse Direction Array

# Changes Made
The baseline CPU profiling showed that Direction.values()
took 674 ms during maze generation. The memory profiling
also showed allocations coming from Direction.values().

Instead of creating a new direction array every time
the loop runs, I created a reusable DIRECTIONS array
inside the Maze class.

I replaced Direction.values() with DIRECTIONS in both
carveMaze() and findReachableNeighbors().

This reduces unnecessary array allocations without
changing the order of directions or the maze algorithms.

# Correctness Testing
- Maze size 10, seed 7:
  - Cells explored: 97
  - Path length: 54
  - Result: Passed

- Maze size 100, seed 123:
  - Cells explored: 9985
  - Path length: 242
  - Result: Passed

- Maze size 500, seed 42:
  - Cells explored: 249979
  - Path length: 1314
  - Result: Passed

- Maze size 2000, seed 42:
  - Cells explored: 3999998
  - Path length: 5110
  - Result: Passed

All four tests matched the original program.

# Performance Results
Maze size: 2000
Random seed: 42

Run 1:
- Generation time: 914.741 ms
- Solving time: 2545.111 ms
- Total time: 3459.852 ms
- GC time: 289 ms
- GC collections: 22
- Peak RSS: 711.86 MiB
- Cells explored: 3999998
- Path length: 5110

Run 2:
- Generation time: 896.830 ms
- Solving time: 2798.599 ms
- Total time: 3695.429 ms
- GC time: 264 ms
- GC collections: 21
- Peak RSS: 679.42 MiB
- Cells explored: 3999998
- Path length: 5110

Run 3:
- Generation time: 977.708 ms
- Solving time: 2704.507 ms
- Total time: 3682.215 ms
- GC time: 358 ms
- GC collections: 23
- Peak RSS: 747.02 MiB
- Cells explored: 3999998
- Path length: 5110

# Median Results
- Generation time: 914.741 ms
- Solving time: 2704.507 ms
- Total time: 3682.215 ms
- GC time: 289 ms
- GC collections: 22
- Peak RSS: 711.86 MiB
- Cells explored: 3999998
- Path length: 5110

# Comparison to Optimization 1
- Generation time decreased by 15.12%.
- Solving time increased by 1.56%.
- Total execution time decreased by 1.56%.
- GC time decreased by 1.03%.
- GC collections decreased by 8.33%.
- Peak RSS decreased by 11.24%.

Reusing the direction array helped reduce unnecessary
memory allocations. Generation time improved, and the
program used less memory compared to Optimization 1.

The solving time increased slightly, but the overall
execution time still decreased. The difference was small
and could also be affected by normal performance variation.

Compared to the original baseline, the program is now
1.60 times faster, with a 37.31% decrease in total
execution time and a 4.01% decrease in peak RSS.

All correctness results remained unchanged.

# Optimization 3 - Replace BFS HashSet and HashMap

# Changes Made
The baseline CPU profiling showed that HashSet.add()
took 1053 ms and HashMap.put() took 604 ms during
the maze-solving process.

The memory profiling also showed HashMap$Node
allocations during BFS.

I replaced the HashSet used for tracking visited
cells with a two-dimensional boolean array.

I also replaced the HashMap used for storing
predecessors with a two-dimensional Cell array.

I updated reconstructPath() to access predecessors
using row and column indexes instead of HashMap.get().

These changes reduce hashing overhead and unnecessary
object allocations while keeping the BFS algorithm
and neighbor traversal order the same.

# Correctness Testing
- Maze size 10, seed 7:
  - Cells explored: 97
  - Path length: 54
  - Result: Passed

- Maze size 100, seed 123:
  - Cells explored: 9985
  - Path length: 242
  - Result: Passed

- Maze size 500, seed 42:
  - Cells explored: 249979
  - Path length: 1314
  - Result: Passed

- Maze size 2000, seed 42:
  - Cells explored: 3999998
  - Path length: 5110
  - Result: Passed

All four tests matched the original program.

# Performance Results
Maze size: 2000
Random seed: 42

Run 1:
- Generation time: 913.995 ms
- Solving time: 555.518 ms
- Total time: 1469.513 ms
- GC time: 94 ms
- GC collections: 14
- Peak RSS: 366.33 MiB
- Cells explored: 3999998
- Path length: 5110

Run 2:
- Generation time: 966.100 ms
- Solving time: 551.792 ms
- Total time: 1517.892 ms
- GC time: 94 ms
- GC collections: 15
- Peak RSS: 376.27 MiB
- Cells explored: 3999998
- Path length: 5110

Run 3:
- Generation time: 1046.369 ms
- Solving time: 562.560 ms
- Total time: 1608.929 ms
- GC time: 93 ms
- GC collections: 15
- Peak RSS: 360.75 MiB
- Cells explored: 3999998
- Path length: 5110

# Median Results
- Generation time: 966.100 ms
- Solving time: 555.518 ms
- Total time: 1517.892 ms
- GC time: 94 ms
- GC collections: 15
- Peak RSS: 366.33 MiB
- Cells explored: 3999998
- Path length: 5110

# Comparison to Optimization 2
- Generation time increased by 5.61%.
- Solving time decreased by 79.46%.
- Total execution time decreased by 58.78%.
- GC time decreased by 67.47%.
- GC collections decreased by 31.82%.
- Peak RSS decreased by 48.54%.

Replacing the HashSet and HashMap with arrays
provided the largest overall performance improvement.

The solving time decreased from 2704.507 ms to
555.518 ms. Memory usage and garbage collection
time also decreased significantly.

Generation time increased slightly even though
the generation code was not changed. This could
be caused by normal variation between runs.

One trade-off is that the arrays allocate space
for every cell, even if BFS does not visit every
cell. However, this worked well for our maze
because almost every cell was explored.

Compared to the original baseline, the program
achieved a 3.87x speedup, a 74.16% reduction in
total execution time, and a 50.60% reduction
in peak RSS.

All correctness results remained unchanged.

# Final Profiling Results
I used VisualVM to profile the optimized maze solver with a maze size of 2000 and a seed of 42.

# CPU Profiling
Main thread: 6345 ms to 2564 ms

generate(): 3282 ms to 1014 ms

carveMaze(): 3056 ms to 813 ms

solve(): 2924 ms to 1417 ms

Both maze generation and solving became faster. HashSet.add(), HashSet.contains(), HashMap.put(), and Direction.values() no longer appear in the displayed CPU profile.

![Final CPU Profiling](profiling/final_cpu.png)

# Memory Profiling
Baseline allocation samples: 1849

Optimized allocation samples: 746

Allocation samples decreased by 59.65%. Using arrays helped reduce unnecessary memory allocations. These samples are not exact allocation counts.

![Final Memory Profiling](profiling/final_memory.png)

# Garbage Collection Profiling
G1New count: 19 to 21

G1Old count: 5 to 1

Total GC events: 24 to 22

Longest pause: 56.9 ms to 23.6 ms

G1New pause time: 501 ms to 142 ms

G1Old pause time: 4.49 ms to 1.16 ms

The optimized version had fewer total garbage collection events and shorter pauses.

![Final GC Profiling](profiling/final_gc.png)

These profiling results were collected separately from the performance benchmarks.

# Final Performance Comparison
The following results are based on the median of three runs without the profiler.

Generation time: 3263.557 ms to 966.100 ms

Solving time: 2634.751 ms to 555.518 ms

Total time: 5873.723 ms to 1517.892 ms

Garbage collection time: 488 ms to 94 ms

Garbage collection count: 28 to 15

Cells explored: 3999998 (unchanged)

Path length: 5110 (unchanged)

The optimized version is approximately 3.87 times faster than the original version. The total execution time decreased by approximately 74.16%.

The number of cells explored and the path length remained the same, showing that the optimizations preserved the expected results.

# Final Memory Comparison
Baseline peak memory usage: 741.63 MiB

Optimized peak memory usage: 366.33 MiB

Memory reduction: 50.60%

The optimized version used about half the memory of the original version. Replacing HashSet and HashMap with arrays helped reduce memory usage because arrays do not require extra hash table entries.

Reusing the direction array also helped reduce unnecessary object creation.

Garbage collection time decreased from 488 ms to 94 ms, showing that the optimized version spent less time on garbage collection.

# Most Effective Optimization
The third optimization had the greatest impact on total execution time. Replacing the BFS HashSet and HashMap with arrays reduced the solving time from 2704.507 ms to 555.518 ms compared to the previous version.

The first optimization also made a large improvement in maze generation by replacing the DFS HashSet with a boolean array.

# Trade-offs
Using arrays makes accessing visited cells and predecessors faster. However, arrays require memory for every grid location, even if some cells are never visited.

Reusing the direction array reduces unnecessary object creation but requires making sure the array is not modified.

# Conclusion
The three optimizations improved execution time, memory usage, and garbage collection performance without changing the maze generation or solving algorithms.

All correctness tests passed, and the number of cells explored and the path length remained unchanged.

Overall, the optimized maze solver is approximately 3.87 times faster and uses about half the peak memory of the original version.

# Testing Environment
Computer: MacBook Air
Processor: Apple M1
CPU cores: 8 (4 performance and 4 efficiency)
RAM: 8 GB
Operating system: macOS 26.6.2
Java version: JDK 24
JVM: Java HotSpot 64-Bit Server VM
Profiling tool: VisualVM 2.2.2
Maze size: 2000 x 2000
Random seed: 42
Each performance test was run three times using separate JVM processes without the profiler. The median results were used to compare performance.