While most packages can be install with pip, there are some key packages that cannot be directly installed with pip. 

# Installing `igraph`:
```python 
%%capture
!apt-get install libcairo2-dev libjpeg-dev libgif-dev
!pip install pycairo
!pip install igraph
```