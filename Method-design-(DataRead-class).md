# Method design 

## __init__(self):

This method (constructor) initialises various instance variables to be used by methods in the current class. The list of all variables initialised for this class and it’s methods are described below:


## whitespace_remover(data_frame)
This function removes whitespace from the CSV (Geeksforgeeks,2025). This assists in preventing sensitive errors due to whitespace. It iterates through each column and checks if the datatype in the data frame is a blank space. If it is it removes the whitespace using the str.strip function

## find_model (model_name,data_frame)
Finds the index for a given model name in the data frame. If it is found, the method returns the index where this model name is located.

## read_in data(path)


This method firstly reads a CSV file and creates a dataframe of the accepted CSV. The white space remover method removes whitespace from the dataframe to reduce likelihood of errors [VM7.1]when searching for case sensitive names of the models. The number of unique components ( number_of_components) and the maximum number of models (number_of_models) for a particular component is stored. For the components that contain less models than the maximum amount the dataframe is populated with dummy model data in order to form even matrices for element wise operations. Costs for dummy models are set to 1e9, rated power is set to 0 and area is also set to 1e9. Additionally, all derating effects are set to 1. This ensures the dummy models are not favoured by the optimiser.
The even CSV is then sorted alphabetically and the indices (PV_index, WT_index etc) for each component are determined. These indices are used in additional methods and are used to instantiate a dictionary used to relax inter-component constraints in the model_variation method.
Lastly the read_in method initialized all the matrices and applied the aggregated derating effects to the rated model parameters. The flow chart below represents this:




