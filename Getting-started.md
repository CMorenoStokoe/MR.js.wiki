# Input data format
All you require is a list of MR estimates (edges):
`{
    source: 'A', 
    target: 'B', 
    beta: 0.5
}`

# Conduct analysis
**Simulate a single intervention:**
simulateIntervention(nodes: array, edges: array, origin: string, delta?: number)
**Usage**

**Paramaters**
nodes
edges
origin
delta(optional)
`
    simulateIntervention(exampleNodes, exampleEdges, 'A', 1)

origin: 
results:
steps:

`
**Output**

**Simulate all interventions:**
`simulateEverything(nodes: array, edges: array, deltasInNodeData: boolean)`

# Optional features
Optionally, you can provide additional information about the traits (nodes) in analysis.
