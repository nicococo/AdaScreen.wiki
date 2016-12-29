###Setup
- install Anaconda w/ Python 2.7 support
- before using distributed computation with the clustermap package,
some environment variables must be set (see _clustermap/conf.py_ for more information). 
Most importantly, the submission queue must be named:
DEFAULT_QUEUE (default is 'all.q')
 

###Frequent Errors
- Scikit-learn LARS solver gives a missing MKL error: 
_conda install mkl_ and _conda install -f numpy_ should resolve this issue


###FAQ
- Support of sparse matrices:
Currently, there is no support of sparse matrices for screening (ie. AdaScreen) as (cf. our paper) sparse data tends to be uncorrelated and there is not much gain using multiple screening hyperplanes. Hence, any solely sphere constraint based screening method is sufficient. Furthermore, if feature are uncorrelated enough, then one pass through them using coordinate descent will give sufficiently good solutions.  