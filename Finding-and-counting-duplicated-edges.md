Counting and finding duplicated edges in an edge table is a common but daunting task and can be a significant bottleneck if your network is large. 

A numerical trick to make it simple is a complex number. A complex number consists of two numbers, one in the real part and the other in the imaginary part, which can an edge as a single complex number. 

For instance, for an edge connecting nodes 10 and 20, we can represent it by a complex number

$$
\text{Edge }(10, 20) \iff 10 + 20 j
$$

With this representation, we can treat an edge as a single number, which makes it substantially easy to find duplicates and compute the frequencies. 