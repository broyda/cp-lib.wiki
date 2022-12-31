# Kuhn's algorithm
The core idea is - there exist atleast one node with indegree = 0 that acts as a "seed".

#Topological sorting
Whenever problem says, prerequisites then topological sorting should be considered.  

Topological sorting is applicable ONLY in case of DAGs (Directed Acyclic Graphs). In case the graph has cycle(s), topological sorting cannot be performed on it.

#### Finding the shortest path from a given node to all other nodes using topological sorting   
Works for DAGs, for graphs with cycles need Djisktra's algorithm.  