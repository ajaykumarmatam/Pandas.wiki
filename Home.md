
Banking data set :
=================


pd.read_csv("bank.csv)"

<img width="716" alt="pandas1" src="https://user-images.githubusercontent.com/92418808/227749303-e618c525-b136-48b9-8d0c-7e7ff33c63da.png">


data is allined properly because data is seperated with ; .so we have to use "sep" while reading data 

pd.read_csv("bank.csv",sep=";")

