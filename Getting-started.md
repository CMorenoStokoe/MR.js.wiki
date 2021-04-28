# Input data format
All you require is a list of MR estimates (edges):
`{
    source: 'A', 
    target: 'B', 
    beta: 0.5
}`

# Conduct analysis
### Format data as a network graph object (G)
`formatData(exampleNodes, exampleEdges)`

const loops = identifyAndRemoveLoops(testData, origin);
const path = calculatePropagationPath(testData, origin);

const propagationResults = propagate(path, origin, 1);

# Optional features
Optionally, you can provide additional information about the traits (nodes) in analysis.
