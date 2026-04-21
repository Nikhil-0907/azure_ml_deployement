Step 1: Create Azure Resources

Go to Azure Portal

Create:

Resource Group

Storage Account (just create, no file upload needed)



👉 Region:



Use East US (recommended)



Step 2: Create Azure ML Workspace

Search: Azure Machine Learning

Click Create

Fill:

Workspace name

Resource group

Region (same as above)

Click Create



Step 3: Open Azure ML Studio

Open your workspace

Click Launch Studio



Step 4: Upload Dataset

Go to Data → Create

Upload your CSV file (e.g., netflix\_titles.csv)

Save dataset





Step 5: Create Notebook

Go to Notebooks

Upload or create training.ipynb



Step 6: Training Code

import pandas as pd

from sklearn.model\_selection import train\_test\_split

from sklearn.linear\_model import LogisticRegression

from sklearn.preprocessing import LabelEncoder

import joblib



df = pd.read\_csv("netflix\_titles.csv")



df = df\[\['release\_year', 'duration', 'rating']]

df\['duration'] = df\['duration'].str.extract('(\\d+)').astype(float)

df = df.fillna(0)



X = df\[\['release\_year', 'duration']]

y = df\['rating']



le = LabelEncoder()

y = le.fit\_transform(y)



model = LogisticRegression(max\_iter=200)

model.fit(X, y)



joblib.dump(model, "model.pkl")





🔹 Step 7: Create score.py



import json

import joblib

import numpy as np

import os



def init():

&#x20;   global model

&#x20;   model\_path = os.path.join(os.getenv("AZUREML\_MODEL\_DIR"), "model.pkl")

&#x20;   model = joblib.load(model\_path)



def run(data):

&#x20;   data = json.loads(data)

&#x20;   X = np.array(data\["data"])

&#x20;   result = model.predict(X)

&#x20;   return result.tolist()



Step 8: Register Model

Go to Models

Click Register

Upload:

model.pkl



Step 9: Create Endpoint

Go to Endpoints

Click Create → Managed Online Endpoint

Fill:

Name

Authentication: Key-based

Create



🔹 Step 10: Add Deployment

Click Add Deployment

Fill:

Deployment name (e.g., my-model-1)

Select model



Step 11: Code + Environment

Upload:

score.py

Select environment:

sklearn (curated)



Step 12: Compute



Choose:



Standard\_DS2\_v2 (safe option)



Instance count:



Set 1 (important to avoid quota issues)





Step 13: Traffic



👉 Set:



my-model-1 = 100%



Step 14: Deploy



Click Review + Create



Wait for:



Provisioning State = Succeeded



Step 15: Test Model



Go to Test tab

{

&#x20; "data": \[\[2020, 90]]

}

Click Test



🔹 Final Output

\[13]











**Problem jo tumhe pehle aayi thi**



❌ FileNotFoundError (CSV nahi mil rahi thi)

❌ LabelEncoder error (mixed types)



👉 Isliye thoda improved code use karo



import pandas as pd

from sklearn.linear\_model import LogisticRegression

from sklearn.preprocessing import LabelEncoder

import joblib



\# Load dataset (make sure CSV uploaded in same folder)

df = pd.read\_csv("netflix\_titles.csv")



\# Select required columns

df = df\[\['release\_year', 'duration', 'rating']]



\# Clean duration column (remove 'min' etc.)

df\['duration'] = df\['duration'].astype(str).str.extract('(\\d+)')

df\['duration'] = df\['duration'].astype(float)



\# Handle missing values

df = df.fillna(0)



\# Features and target

X = df\[\['release\_year', 'duration']]

y = df\['rating'].astype(str)   # IMPORTANT FIX



\# Encode target

le = LabelEncoder()

y = le.fit\_transform(y)



\# Train model

model = LogisticRegression(max\_iter=200)

model.fit(X, y)



\# Save model

joblib.dump(model, "model.pkl")



print("Model trained and saved successfully")

