###Setup
- install Anaconda w/ Python 2.7 support
- before using distributed computation with the clustermap package,
some environment variables must be set (see clustermap/conf.py for more information). 
Most importantly, the submission queue must be named:
DEFAULT_QUEUE (default is 'all.q')
 

###Frequent Errors
- Scikit-learn LARS solver gives a missing MKL error: 
conda install mkl should resolve this issue
