# Handling -1 when array actually contains negative numbers

Create a separate done[n] array. So by cross referencing the done array, we know whether the cache array has a computed -1 or a default -1.

```C++
if (done[n]) {
   return cache[n];
}
```

# Check stack size before calling stack.top() or such

```C++
if (!st.empty()) {
   st.top();
   st.pop();

}

```

# Search techniques using lb and upperbounds  
* For <=, use upperbound  
* For <, use lowerbound

For the inequality **m > y**, this essentially becomes:
**N - (# elements <= y)**  
Can be found using two approaches:  
* end() - upper bound(y)  or  
* N - (upper bound(y) - begin())

For the problem STL App 5.1 Count how many intervals wherein a specific number lies, the key idea is to transform the intervals (wherein it is difficult to apply sorting on pairs) to a disjoint set argument e.g. count the number of elements in the complement set. E.g. we want to find  
How many intervals wherein y >= Li AND y <= Ri  
The complement is y < Li OR y > Ri  
Transform this to a form upperbound and lowerbound functions can understand e.g.  
Li > y OR Ri < y  Count them individually and notice that they are disjoint sets so we can just sum them up to get the answer (after using some math for complement etc.)