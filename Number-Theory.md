# Why we prefer a check such as i*i <= n instead of i <= sqrt(n)?
Because we incur an extra log(n) cost when performing a sqrt function. Using the former variant means no cost at all.