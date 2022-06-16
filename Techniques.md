# 1. Cardinality technique
For example, in a m * n grid with towers which can guard all cells vertically and horizontally, the number of unguarded rectangles is based on the two diff arrays (**x-diff** and **y-diff**). The count of xdiffs was 4 and counts of ydiffs was 3 and the number of unguarded rectangles is really all the possible **xdiff** and **ydiff** combinations.  

# 2.
```C
if (x < 0) {
   x = 1;
} else {
  x = x;
}
```
use
```C
x = max(1, x);
```



