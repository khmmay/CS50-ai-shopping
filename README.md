\# 🛒 Online Shopping Prediction (CS50 AI)



\## 📌 Overview

This project implements a machine learning model to predict whether a user will generate \*\*revenue\*\* during an online shopping session.



Using real-world browsing data, the model learns patterns in user behavior and classifies sessions as either:

\- \*\*Revenue = True\*\*

\- \*\*Revenue = False\*\*



\---



\## 🧠 Problem Formulation



This is a \*\*binary classification problem\*\*:



\- \*\*Input (X)\*\* → User session features  

\- \*\*Output (y)\*\* → Whether the user generated revenue  



\---



\## 📊 Dataset



Each row represents a user session with features such as:



\- Number of administrative pages visited  

\- Time spent on different page types  

\- Bounce rate and exit rate  

\- Page values  

\- Month of visit  

\- Visitor type (new or returning)  

\- Weekend indicator  



\---



\## ⚙️ Data Preprocessing



The dataset is loaded from a CSV file and converted into:



\- \*\*Evidence (X)\*\* → list of feature lists  

\- \*\*Labels (y)\*\* → list of 0/1 values  



\### Key transformations:



\- Convert strings to numeric types (`int`, `float`)  

\- Encode categorical variables:

&#x20; - \*\*Month\*\* → integer (Jan=0, ..., Dec=11)  

&#x20; - \*\*VisitorType\*\* → 0/1  

&#x20; - \*\*Weekend\*\* → 0/1  

&#x20; - \*\*Revenue\*\* → label (0/1)  



\---



\## 🤖 Model



The project uses:



👉 \*\*k-Nearest Neighbors (k-NN)\*\*



\- Classifies a session based on the closest training examples  

\- Distance-based learning algorithm  

\- No explicit training phase  



\---



\## 🔍 Training Process



1\. Load and preprocess data  

2\. Split into training and testing sets  

3\. Train k-NN model (`k = 1`)  

4\. Predict labels for test data  



\---



\## 📈 Evaluation Metrics



The model is evaluated using:



\- \*\*Sensitivity (True Positive Rate)\*\*  

&#x20; - Measures how well the model identifies positive cases  



\- \*\*Specificity (True Negative Rate)\*\*  

&#x20; - Measures how well the model identifies negative cases  



\---



\## 📊 Example Output



```

Correct: 4100

Incorrect: 900

True Positive Rate: 0.42

True Negative Rate: 0.89

```



\---



\## 📂 Project Structure



```

shopping/

│── shopping.py      # Main program

│── shopping.csv     # Dataset

```



\---



\## ▶️ Usage



Run the program:



```bash

python3 shopping.py shopping.csv

```



\---



\## 🧩 Key Concepts



\- Supervised learning  

\- k-Nearest Neighbors (k-NN)  

\- Feature engineering  

\- Data preprocessing  

\- Model evaluation  



\---



\## 🚀 Possible Improvements



\- Tune value of \*\*k\*\* for better accuracy  

\- Normalize features for improved distance calculation  

\- Try other models (e.g., logistic regression, decision trees)  

\- Perform cross-validation  

\- Handle class imbalance  



\---



\## 💡 What Makes This Interesting



This project demonstrates how raw behavioral data can be transformed into meaningful predictions using machine learning.



It highlights:

\- The importance of \*\*data preprocessing\*\*

\- The impact of \*\*feature representation\*\*

\- The trade-offs in simple vs. complex models  



\---



\## 📚 Acknowledgements



This project is part of Harvard's \*\*CS50: Introduction to Artificial Intelligence with Python\*\*.



\---



\## 👨‍💻 Author



Karl Henrik May

https://github.com/khmmay

