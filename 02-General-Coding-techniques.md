# Handling -1 when array actually contains negative numbers

Create a separate done[n] array. So by cross referencing the done array, we know whether the cache array has a computed -1 or a default -1.

```C++
if (done[n]) {
   return cache[n];
}
```