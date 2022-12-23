## Dynamic Programming on Trees
Do not mix recursion and memoization inside one for loop say within the for loop that invokes the dfs.Instead separate them out because in harder problems, that's useful.
```C++
for (int v: adj[u]) {
   if (v != p) {
      dfs(v, u);
      dp[something] = 
   }   
}

// Instead of the above
for (int v: adj[u]) {
   if (v != p) {
      dfs(v, u);
   }   
}
for (int v: adj[u]) {
   if (v != p) {
      dp[something] = 
   }   
}
```