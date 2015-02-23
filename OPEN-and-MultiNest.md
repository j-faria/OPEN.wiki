## The OPEN - MultiNest interface

When we are looking for planets in RV data, it is important to assess how apropriate a given model is, and how well it fits the data. In the Bayesian framework, model comparison can be done by calculating the evidence, or marginal likelihood, for all competing models. This is what OPEN uses MultiNest for.

MultiNest (MN) is a Bayesian inference tool which calculates the evidence and explores the parameter space which may contain multiple posterior modes and pronounced (curving) degeneracies in moderately high dimensions. MultiNest was developed by Farhan Feroz and Mike Hobson, and it is freely available for academic use. More information can be found [here](http://ccpforge.cse.rl.ac.uk/gf/project/multinest/).

For inference in RV datasets, I have modified the MN code in a way that provides better integration with OPEN. The basic idea is to automatically edit the `namelist` file which serves as input to MN and then call a thin wrapper around the main code, which takes care of reading the RV data amongst other things. 
From the user's point of view, basic use should be acomplished from within OPEN, by calling the `nest` command, with its several options.

### The `nest` command

    OPEN [1]: nest -h
    Usage:
       nest 
       nest [options]
    Options:
       -u            User sets the namelist file
       -r            Resume from a previous MultiNest run
       -v            Be verbose on output and plots
       --gp          Perform model selection within Gaussian Process framework
       --jitter      Include a jitter parameter (incompatible with --gp)
       --train=None  Train the GP on quantity before using it in the RVs
       --lin=None    Include linear dependence on quantity in the model
       --ncpu=<cpu>  Number of threads to use; by default use all available
       --noplot      Do not produce result plots
       --saveplot    Save all plots (does nothing if --noplot is given)
       --feed        Force feedback on the progress of the evidence calculation
       --MAPfeed     Force feedback on the current MAP parameters
       --maxp=mp     Maximum number of planets to include in automatic run [default: 3]
       --restart     Fully restart a previous automatic model selection run



### Editing the namelist file

OPEN uses the file _OPEN/multinest/namelist1_ to set input options for MN. This is the file which is automatically edited every time the `nest` command runs. With the `-u` option, however, the user can run MN by setting the namelist options directly. 

The most common options one would want to change are

    nest_context = 000
    ! nest_context has three numbers: xyz
    !   x=1 "normal" regression, x=2 GP regression, x=3 GP without planets
    !   y = number of planets in the model
    !   z=1 don't include jitter term, z=2 include jitter term


The user can change the directory where output files are saved (usually, keep the `chains/` prefix and just change the root for the filenames)

    nest_root='chains/nest-'


Set the maximum number of iterations for MN

    nest_maxIter=10000
    
And get live feedback on the sampling (current value of the evidence, etc) and the MAP parameters

    nest_fb=.true.
    nest_MAPfb=.true.


## Automatic model selection run

As of now, OPEN can run an _automatic_ model selection run, by comparing the evidence values of models with up to 3 planets. There is an intricate process going on in the background to ensure that the evidence calculation for each model can be restarted at any point. So, if one finds that MN converged for a constant model but not for a 2-planet model (because `maxIter` is too small), it is possible to run `nest -r` and restart the calculation, while not affecting the previous results.

## Priors

MN requires priors to be set for every model parameter. The mathematical form for the priors is set in the file _OPEN/multinest/nestwrap.F90_:subroutine **getLogLike** and the limits/parameters are set in _OPEN/multinest/main.F90_. The following table show the default settings



Parameter | Prior | limits
--- | --- | ---
period(s) | Jeffreys | 0.2 - timespan
eccentricity | Beta | 0 - 1 (a=0.867, b=3.03)
long. periastron | Uniform | 0 - 2pi
time of periastron | Uniform | min(t) - min(t)+Pmax
semi-amplitude | Uniform | 1 - range(RV)
systematic velocity | Uniform | -2129 - 2129
jitter | mod. Jeffreys | 0 - 2129 (knee=1)
