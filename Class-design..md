The developed methods serve to execute the formulation of the developed framework with regards to MG component selection and sizing. The implementation methods are grouped under two classes. A read in class which handles matrix formulation and data initialisation as well as an optimisation class which contains methods that implement and execute the optimisation framework.

# DataRead
The DataRead consist of various methods to initialise instance variables, formulate matrices consisting of model data, account for uneven data and remove whitespace from the CSV. The following details the functionality of each method and provides in depth explanation to their operation. 

# Optimisation(DataRead)
The optimisation class consists of method and instance variables used to formulate and solve the problem using CVXPY functions. This class inherits from the data read class which enables access to the instance variables and methods from the previous class.

See Method design for details and variables in both methods.