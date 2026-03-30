The optimisation class consists of method and instance variables used to formulate and solve the problem using CVXPY functions. This class inherits from the data read class which enables access to the instance variables and methods from the previous class. Examples of this cross class referring is detailed in the following methods:

# __init__(self):
This method initialises various instance variables to be used by methods in the current class. The list of all variables initialised for this class and it’s methods are described below:

| Variable   | Description |
| -------- | ------- |
| optimal_solution   | A matrix of integer nonnegative decision variables representing the quantity of each model selected for each component type. |
| solution_area_required | An expression calculating the cumulative area of all selected types of generation. |
|area_limit|The area limit for microgrid solution.|
|area_slack|A decision variable that enables the optimiser to calculate solutions by accounting for additional (slack area).|
|component_capex|The unit CAPEX based on selected components and model quantities.|
|labour_capex|The labour CAPEX based on selected components and model quantities.|
|Replacementunits|Matrix that stores the quantity of replacements models required.|
|replacement_cost|The total costs for replacement models.|
|om_total_cost|Expression for operational and maintenance cost for the entire project lifetime.|
|total_fuel_cost|Total cost for fuel|
|goal|Expression that represents the sum of the CAPEX and OPEX expressions.|
|answer|Represents the fully defined model including the objective function (goal) and the constraints|
|base_constraints|Array that stores the base constraints for the system.|
|ban_constraint|Array that stores the appended constraints for the system.|
|area_constraint|Stores the expression for area constraint.|
|model_dict|Dictionary indicating the specific model (the column) of the specific type (row) that is being selected for the model_variation method.|



