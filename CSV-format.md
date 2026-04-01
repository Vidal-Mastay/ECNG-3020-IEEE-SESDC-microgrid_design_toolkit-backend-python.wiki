# CSV format
The CSV format is represented by the image below:
<img width="1427" height="339" alt="image" src="https://github.com/user-attachments/assets/44258852-b6a1-4ade-9298-aeb204617ce9" />

The headings are case sensitive and must be entered exactly as shown above. The definition for each heading and expected data type is as follows:
1.	Model name(string)-The manufacturer model name
2.	Component type(Case sensitive string)- The component the model is classified as.
3.	Unit cost(float)- The  cost of one unit of the model 
4.	Labour cost(float)- The cost to install the model
5.	Omcost(float)- Annual maintenance and operational costs 
6.	Rated power(float)- The power rating of the model in Kw (Kwh for batteries)
7.	Rated Lifetime(integer)- The lifespan of the model in years.
8.	Area of model(float)- The unit area of the model in m^2.
9.	DustP, WindP, SolarP, HumidityP(float)- The environmental derating on the power rating of the component
10.	DustL, WindL, SolarL, HumidityL(float)- The environmental deratings on the lifetime of the model.
11.	Maintenance(float)-The maintenance factor value used uprate the lifetime of a model.

It should be noted that Components data are case sensitve. 

The list of accepted components currently types are:
'PV'
'Wind turbine'
'Diesel Generator'
'Inverter'
'Energy storage'
'Solar Power management'
'Wind Power management'
'Generator Power management'

