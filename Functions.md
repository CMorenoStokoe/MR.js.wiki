# Functions
Arguments and outputs given as Typescript type guard notation

###  identifyAndRemoveLoops (G:jsnx.classes.DiGraph, root:string):Array<Array<string>>
Identifies loops in network graphs. Deletes the last edge to break loops.
Output = list of edges in data identified as the last edge in loops.

### calculatePropagationPath = (G:jsnx.classes.DiGraph, root:Node):Paths
Depth-First Search Traversal Variant
'One step forward two steps back'
Description: 
nb.exhausted=resolved
1. Get node n from queue 
2. Check if all predecessor nodes of n have already been searched exhaustively
    3. Resolve node if all predecessor nodes are resolved, add successors of node n to queue
    4. If not: add to end of queue, add unresolved predecessors to front if queue
6. Continue until all nodes have been exhausted (predecessor nodes exhaustively searched)

For comparison to BFS and DFS search methods see docs

### propagate(graph, root, valueChange)
Propagation MR

Description
This script is designed to calculate the propagating effects of 
changing a precursor node's value by changing the successor node's
value by the edge beta weight.

For note on Javascript fuzzy number representation see docs
