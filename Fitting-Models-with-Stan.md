## Stan Installation

[Stan](https://mc-stan.org/) is a powerful software tool for the implementation of Bayesian models. Because Stan is written in C++, it is compatible with a suite of programming languages including Python, R, MATLAB, Julia, Scala, and more. For detailed installation instructions, see [here](https://mc-stan.org/users/interfaces/).

## Stan Code

Stan code uses syntax similar to C++. Stan code files are identified by the `.stan` file extension. See the [Stan language documentation](https://mc-stan.org/docs/2_26/reference-manual/index.html) for an overview of the language. [Case studies](https://mc-stan.org/users/documentation/case-studies.html) and [tutorials](https://mc-stan.org/users/documentation/tutorials.html) are available on the Stan website as well. The `stan_code` directory in this repo contains the code for all of the models presented in the manuscript.

## PyStan

[PyStan](https://mc-stan.org/users/interfaces/pystan.html) is the Python Stan interface. All results of this work were generated using PyStan. In this repo, the notebook `fit_models.ipynb` in the `notebooks` directory implements our models and outputs the results in the `results` directory. The data used for model fitting, ground truth, and cross validation is found in the `data` directory and its corresponding sub-directories. The notebook `figures.ipynb` in the `notebooks` directory takes the model results and outputs the figures we use in the paper into the `figures` directory.