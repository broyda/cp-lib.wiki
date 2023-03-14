# Simple adjacency list representation
```cpp
vector<int> adj[n + 1];
```
If we create an array of vectors, that need not be sent as &adj inside a function since all arrays are passed by reference.  

# Kuhn's algorithm
The core idea is - there exist atleast one node with indegree = 0 that acts as a "seed".

#Topological sorting
Whenever problem says, prerequisites then topological sorting should be considered.  

Topological sorting is applicable ONLY in case of DAGs (Directed Acyclic Graphs). In case the graph has cycle(s), topological sorting cannot be performed on it.

#### Finding the shortest path from a given node to all other nodes using topological sorting   
Works for DAGs, for graphs with cycles need Djisktra's algorithm.  

# BFS Coding
**Problems discussed**
1. Shortest path from source to destination given that certain cells are blocking. Uses implicit graph concept for the solution.  
2. Print path for the above.  
3. Variant wherein traversal is replaced by a knight. Manhattan distance = 3 concept
4. How many shortest paths exist in the first problem


**Key takeaways**
1. First problem: In BFS, the distance array itself acts like a visited array. We initialize the distance to specific nodes as infinity, so in case distance is infinity, then its unvisited.  
2. More relaxing and general condition  (note: since BFS traverses layer by layer, it is guaranteed that there are no multiple distances involved here. The only distance is the one set by the condition below e.g. current node's distance + 1
```Cpp
// "node" is current's neighbor
if (dist[node] > dist[cur] + 1) {
   dist[node] = dist[cur] + 1;
}
// instead of 
if (dist[node] = 1e9) {
   dist[node] = dist[cur] + 1;
}
```
3. Data structure wise, the explicit version of the graph is easier to deal with than the implicit grid based data structure. Logic remains pretty much the same.Implicit means you're creating a graph from the rules inherent in the problem statement. Explicit means to use a proper data structure for the graph (say, adjacency list).
4. Instructor mentions there are only a limited set of ideas.

# 0-1 BFS Theory
There is an interesting property of the queue that is used to push/pop the nodes into. Beyond a certain line will be nodes which are at a distance (x+1) and not x. x is the distance of the node that we are currently processing (e.g. the queue's top). Technically, we use DEQUE to push at the back. So some nodes may be pushed twice into the queue.

# How to keep track of IN-TIME and OUT-TIME?

```cpp
int count = 0; // global
int in_time[n];
int out_time[n];
void dfs(int node) {
   in_time[node] = count++;
   // No need for a special check on the leaf node since the following 
   // for loop won't be executed   
   for (neighbor: adj[node]) {
      dfs(neighbor);
   }
   out_time[node] = count++;
}
```

# DFS Snippet

```cpp
void dfs(int node, vector<int> adj[], int visited[], int ans[]) {
	ans[node] = 0;
    visited[node] = 1; 
    pr(node, ans[node]);
    for(auto nbr : adj[node]) {
    	pr(nbr);
        if(!visited[nbr]) {
            dfs(nbr, adj, visited, ans);
            ans[node] += (1 + ans[nbr]); 
        }
    }
}

void solve() {
	int n;
	cin >> n;
	vector<int> adj[n + 1];
	int visited[n+1] = {0};	
	for (int i = 2; i <= n; ++i)
	{
		int m;
		cin >> m;
		adj[i].push_back(m);
		adj[m].push_back(i);
	}
        // Debugging only - print adjacency matrix
	for (int i = 0; i <= n; ++i)
	{
		for (auto x: adj[i]) {
			pr(i, x);
		}
	}
	int ans[n+1];
	dfs(1, adj, visited, ans);

	
}


```

# Prim's versus Kruskal's algorithms - which ones to use when?

Depends on the problem at hand. Complexity wise they are pretty much the same. However, there may be some problems that are better "suited" to the underlying implementation of either one of these two mainstream algorithms. So it's good to know the implementation of both.  

## Prim's sample implementation
```cpp

```

## Kruskal's sample implementation
```cpp

```


# Debugging 
1. For 0-based graphs, define the adjacency matrix in the (n) format.  
   For 1-based graphs, define the adjacency matrix in the (n + 1) format. Else program leads to hard to find bugs.  