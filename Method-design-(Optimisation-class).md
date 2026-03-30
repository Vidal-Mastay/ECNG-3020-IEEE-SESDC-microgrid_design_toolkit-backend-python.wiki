The optimisation class consists of method and instance variables used to formulate and solve the problem using CVXPY functions. This class inherits from the data read class which enables access to the instance variables and methods from the previous class. Examples of this cross class referring is detailed in the following methods:

## 1 __init__(self):
This constructor initialises various instance variables to be used by methods in the current class. The list of all variables initialised for this class and it’s methods are described below:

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

## 2.Solution_Setup ( project_lifetime, peak_load_demand, battery_decision, BatteryCapacity, area_limit, fuel_capacity_value, Heatrate, fuel_cost)

This method uses accepted parameter in conjunction with earlier developed matrices to form expressions to be used by the optimiser for constraint modeling and to determine the final CAPEX and OPEX. A table of accepted parameters and definitions is shown below:

| Variable   | Description |
| -------- | ------- |
|project_lifetime|The lifetime of the MG in years.|
|peak_load_demand|The peak load demand for the microgrid in Kw.|
|battery_decision|Binary parameter to determine if batteries are part of the solution.|
|BatteryCapacity|The required capacity for batteries in Kwh|
|area_limit|The area limit for the microgrid in m^2.|
|fuel_capacity_value|Scaling factor to model fuel efficiency.|
|Heatrate|Average heat rate value of the fuel.|
|Fuel_cost|Cost of the fuel in /MMBTU.|

The first expressions defined is the decision variable matrix. The dimensions of this matrix are based on the number of components and maximum number of models from the read_in class. The expressions that are defined from this point onwards utilise the decision variable matrix. Expressions for CAPEX are defined as the sum of CAPEX expressions for components and CAPEX expressions for labour to install the models. The OPEX expression is defined as sum of operational and maintenance cost, the total cost of fuel and costs of replacements. 
Following the expressions for costs are the expressions for constraints. The base constraints expressions defined the framework are then implemented. If the user choses to include battery storage, then intercomponent constraints to model behaviour between batteries, power management devices and generation are also included as base constraints.

## 3.Solving(self)
This method constructs and solves the formulated problem by combining all defined constraints with the objective function (goal) and executes it using the selected solver.

## 4.clear_added_constraints(self)
This method clears additional constraints. Used to reset problem to only consider the base constraints.

## 5. Component_list(self)
This method accepts the index of any type of generation for omission. Firstly, the accepted index is validated to ensure it corresponds to one of the three predefined types of generation (PV, Wind, Diesel). If the corresponding index is found all models corresponding to that index are constrained to 0. Additionally, the slack area variable is implemented in this method to allow the optimiser to execute at the cost of increasing the required area(requires user to check if slack is being used).

## 6. omit_generation(self,generation_type)
This method accepts the index of any type of generation for omission. Firstly, the accepted index is validated to ensure it corresponds to one of the three predefined types of generation (PV, Wind, Diesel). If the corresponding index is found all models corresponding to that index are constrained to 0. Additionally, the slack area variable is implemented in this method to allow the optimiser to execute at the cost of increasing the required area (requires user to check if slack is being used).

## 7. model_variation(self,generation_type)
This method is used to choose a specific model from the chosen component types after the initial solution. Firstly, the index of the chosen model is found using the find_model method. The vectoral position of this model in the dataframe is found using the location of the matching index. The corresponding row and column of this position are found. Key values pairs are initialised using the model_dict dictionary. Using the dimensions of the dataframe in conjunction with key value pairing of the 
