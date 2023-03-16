# Why we prefer a check such as i*i <= n instead of i <= sqrt(n)?
Because we incur an extra log(n) cost when performing a sqrt function. Using the former variant means no cost at all.

# Global versus method local declaration of an array
In a method local array, the max size of an array is less than what could have been defined globally.