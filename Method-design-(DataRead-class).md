# Method design 

## __init__(self):

This method (constructor) initialises various instance variables to be used by methods in the current class. The list of all variables initialised for this class and it’s methods are described below:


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





