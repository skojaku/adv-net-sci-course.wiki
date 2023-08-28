Counting and finding duplicated edges in an edge table is a common but daunting task and can be a significant bottleneck if your network is large. 

A numerical trick to make it simple is a complex number. A complex number consists of two numbers, one in the real part and the other in the imaginary part. Since an edge is a pair of two integers, an edge can be represented as a single complex number. 

For instance, for an edge connecting nodes 10 and 20, we can represent it by a complex number

$$
\text{Edge }(10, 20) \iff 10 + 20 j
$$

With this representation, we can treat an edge as a single number, which makes it substantially easy to find duplicates and compute the frequencies. More concretely, for undirected networks, we can pair two integers by 
```python 
# Pairing 
import numpy as np 
src_trg = np.maximum(src, trg) + 1j * np.minimum(src, trg)
```
where `np.maximum` and `np.minimum` is to ensure that (src, trg) and (trg, src) result in the same complex number. If the edges are directed, these two functions are not needed. 

Once we converted to complex numbers, it is easy to find and count duplicates by using `numpy.unique` function with flags `return_counts=True`.

We can depair a complex number to get the node ID pair by 

```python
src, trg = np.real(src).astype(int), np.imag(trg).astype(int)
``` 

