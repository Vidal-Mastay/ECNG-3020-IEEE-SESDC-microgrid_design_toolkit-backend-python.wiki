# IEEE SESDC microgrid Toolkit 
Welcome to the ECNG-3020-IEEE-SESDC-microgrid_design_toolkit-backend-python wiki

This wiki details the design of modular back-end functions pertaining to System Desgin and Cost projections based on a developed framework. This framework allows the selection  of manufacturer models of microgrid (MG) components based on a given dataset, predefined parameters, constraints and cost expressions. This allows for the generation of cost-effective system solutions. The implemented functions in Python allow users to obtain optimal results based on a given dataset and initial parameters. Furthermore, the functions allow users to view different design scenarios and be informed on the cost impact of variations in model and component selection. This tool is designed to support informed decision making, particularly for users with limited technical expertise or data

## Scope
The scope of this implementation is limited to only executing the developed framework and solving the formulated optimisation problem. Hence, the scope of the implementation is limited to:
1.	Data input (CSV)
2.	Constructing matrices of relevant data for elementwise operations.
3.	Formulating cost expressions
4.	Formulating and appending constraints
5.	Solving the formulated problem 
6.	Executing workflows of developed functions.
The implementation produces a list of component selection, costs outputs and solution configuration.

## Navigation
See the following for further information on [CSV format](https://github.com/Vidal-Mastay/ECNG-3020-IEEE-SESDC-microgrid_design_toolkit-backend-python/wiki/CSV-format), [Classes](https://github.com/Vidal-Mastay/ECNG-3020-IEEE-SESDC-microgrid_design_toolkit-backend-python/wiki/Class-design.) ([DataRead](https://github.com/Vidal-Mastay/ECNG-3020-IEEE-SESDC-microgrid_design_toolkit-backend-python/wiki/Method-design-(DataRead-class)) and [Optimisation](https://github.com/Vidal-Mastay/ECNG-3020-IEEE-SESDC-microgrid_design_toolkit-backend-python/wiki/Method-design-(Optimisation-class))) and python code. 
