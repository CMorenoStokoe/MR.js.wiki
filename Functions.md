# Functions
Arguments and outputs given as Typescript type guard notation

###  identifyAndRemoveLoops (G:jsnx.classes.DiGraph, root:string):Array<Array<string>>
Identifies loops in network graphs. Deletes the last edge to break loops.
Output = list of edges in data identified as the last edge in loops.