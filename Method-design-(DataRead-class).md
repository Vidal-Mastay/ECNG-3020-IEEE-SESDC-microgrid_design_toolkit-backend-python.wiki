# Method design 

## __init__(self):

This method (constructor) initialises various instance variables to be used by methods in the current class. The list of all variables initialised for this class and it’s methods are described below:

|Variable|Definition|
| -------- | ------- |
|CSV_file|Variable used to reference the dataframe created from the CSV.|
|PV_index|Index corresponding to photovoltaic component in the data frame, used to reference its position in matrices|
|WT_index|Index corresponding to wind turbine component in the data frame|
|DG_index|Index corresponding to Diesel generator component in the data frame|
|INV_index|Index corresponding to Inverter component in the data frame|
|BAT_index|Index corresponding to battery component in the data frame|
|PV_cc_index|Index corresponding to PV charge controller component in the data frame.|
|WT_cc_index|Index corresponding to wind turbine charge controller component in the data frame.|
|DG_cc_index|Index corresponding to Diesel generator converter component in the data frame.|
|model_unit_cost|Matrix that stores the unit cost for each model.|
|model_power_rating|Matrix that stores the power rating for each model.|
|rated_lifetime|Matrix that stores the rated lifetime for each model.|
|model_unit_area|Matrix that stores the unit area for each model.|
|labour_cost|Matrix that stores the labour costs to install for each model.|
|maintenance_factor|Matrix that stores the maintenance factor to install for each model.|
|model_maintenance_cost|Matrix that stores the maintenance cost for each model.|
|number_of_components|The number of unique components in the CSV. Used to set the rows for each matrix.|
|number_of_models|The maximum number of models in the CSV. Used to set the columns for each matrix.|
|model_effective_power|Matrix that stores the effective power for each model. Calculated by applying the aggregated power derating effects to the model_power_rating.|
|model_effective_lifetime|Matrix that stores the effective lifetime for each model. Calculated by applying the aggregated lifetime derating effects to the rated lifetime matrix|
|Intercomponent_constraints|Dictionary used to relax intercomponent constraints in later methods.|

## whitespace_remover(data_frame)
This function removes whitespace from the CSV (Geeksforgeeks,2025). This assists in preventing sensitive errors due to whitespace. It iterates through each column and checks if the datatype in the data frame is any datatype. If it is it removes the whitespace using the str.strip function

## find_model (model_name,data_frame)
Finds the index for a given model name in the data frame. If it is found, the method returns the index where this model name is located.

## read_in data(path)


This method firstly reads a CSV file and creates a dataframe of the accepted CSV. The white space remover method removes whitespace from the dataframe. Then the number of unique components ( number_of_components) and the maximum number of models (number_of_models) for a particular component is stored. For the components that contain less models than the maximum amount the dataframe is populated with dummy model data in order to form even matrices for element wise operations. Dummy model are set to exaggerated suboptimal values to ensures the dummy models are not favoured by the optimiser.
The even CSV is then sorted alphabetically and the indices (PV_index, WT_index etc) for each component are determined. These indices are used to identify the rows of developed matrices corresponding to the component type in additional methods. 
A dictionary is initialised to relax inter-component constraints in the model_variation method.
Lastly the read_in method initialises all the matrices and applies the aggregated derating effects to the rated model parameters. 
The flow chart below represents this:

<img width="441" height="974" alt="image" src="https://github.com/user-attachments/assets/0eaddf0e-bc6f-4ef6-bc60-44d23d11dc84" />





