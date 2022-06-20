## (1) Perform two operations on return statement  

Refer to union find code with path compression  
```C++
return parent[i] = findParent(parent[i]);
```

## (2) Read and populate a 2D n * m matrix  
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

## (3) A 10000 * 10000 2-D array takes huge space. So don't use them and find an alternative way  

