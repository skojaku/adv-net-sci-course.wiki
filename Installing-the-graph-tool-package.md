[graph-tool](https://graph-tool.skewed.de/) is a highly efficient and comprehensive Python package designed for network analysis. It excels in community detection, particularly with Bayesian stochastic block models.

Installing graph tool used to be a research project by its own, since it had a number of dependencies with other packages to build up. Fortunately, the pre-compiled version is made available in 2019, which you can install without hustle. 

# General instruction 

See [Official instruction](https://git.skewed.de/count0/graph-tool/-/wikis/installation-instructions) for how to install graph tool

# Colab

If you are using Google Colaboratory, graph tool can be installed by 

```python 
%%capture
!echo "deb http://downloads.skewed.de/apt bionic main" >> /etc/apt/sources.list
!apt-key adv --keyserver [keys.openpgp.org](http://keys.openpgp.org/) --recv-key 612DEFB798507F25
!apt-get update
!apt-get install python3-graph-tool python3-cairo python3-matplotlib
```