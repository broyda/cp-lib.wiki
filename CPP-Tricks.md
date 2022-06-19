## (1) Perform two operations on return statement  

Refer to union find code with path compression  
```C++
return parent[i] = findParent(parent[i]);
```

## (1) Read and populate a 2D n * m matrix  
```C++
void solve() {
    int n, m;
    cin >> n >> m;
    int a[n][m];

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            cin >> a[i][j];           
        }        
    }
}

```

