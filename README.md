# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### Date: 02/05/2026


### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:
```
#exp5
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from statsmodels.tsa.seasonal import seasonal_decompose

df = pd.read_csv("Walmart_sales.csv")

print("Columns:", df.columns)

df['Date'] = pd.to_datetime(df['Date'])

df = df.sort_values('Date')

data = df['Weekly_Sales']

data = pd.to_numeric(data, errors='coerce')
data = data.dropna()

data.index = df['Date']

print("\nFIRST FIVE ROWS:")
print(data.head())

plt.figure(figsize=(10,4))
plt.plot(data)
plt.title("Walmart Sales Time Series")
plt.xlabel("Date")
plt.ylabel("Sales")
plt.grid()
plt.show()

decomposition = seasonal_decompose(data, model='additive', period=52)

trend = decomposition.trend
seasonal = decomposition.seasonal
residual = decomposition.resid

plt.figure(figsize=(10,4))
plt.plot(seasonal)
plt.title("Seasonal Component")
plt.grid()
plt.show()

plt.figure(figsize=(10,4))
plt.plot(trend)
plt.title("Trend Component")
plt.grid()
plt.show()

decomposition.plot()
plt.show()

```


### OUTPUT:
FIRST FIVE ROWS:
<img width="813" height="184" alt="image" src="https://github.com/user-attachments/assets/334977ee-2c56-4d74-a75c-456d4bd4a29f" />



PLOTTING THE DATA:
<img width="845" height="334" alt="image" src="https://github.com/user-attachments/assets/8d14a001-8fee-4315-b1a3-4d96ce407503" />

SEASONAL PLOT REPRESENTATION :
<img width="794" height="325" alt="image" src="https://github.com/user-attachments/assets/48f47217-cc1d-4d82-9128-97b85d4dec62" />



TREND PLOT REPRESENTATION :
<img width="755" height="329" alt="image" src="https://github.com/user-attachments/assets/c7885557-91d6-4079-a8d3-a6f999a512fc" />

OVERAL REPRESENTATION:
<img width="704" height="408" alt="image" src="https://github.com/user-attachments/assets/cd4b53a9-2f33-462d-9e5e-2ee67b241d82" />




### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
