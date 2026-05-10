\# MBTI Personality Prediction



This project applies machine learning techniques to predict MBTI personality traits from social media text data.



The task is treated as four binary classification problems based on the MBTI dimensions:



\- Introversion / Extroversion (I/E)

\- Intuition / Sensing (N/S)

\- Thinking / Feeling (T/F)

\- Judging / Perceiving (J/P)



\---



\## Project Overview



The project includes text preprocessing, feature extraction using TF-IDF, and machine learning model training for personality trait prediction.



The dataset contains MBTI personality types and user posts, which are cleaned and transformed into numerical features before training.



\---



\## Features



\- Text cleaning and preprocessing

\- Removal of URLs, separators, non-alphabetic characters, and MBTI type mentions

\- Splitting MBTI labels into four personality dimensions

\- TF-IDF feature extraction

\- Binary classification for each MBTI trait

\- Model evaluation using classification metrics



\---



\## Technologies Used



\- Python

\- pandas

\- NumPy

\- Matplotlib

\- scikit-learn

\- TF-IDF Vectorizer

\- VS Code / Jupyter Notebook



\---



\## Dataset



The project uses the MBTI personality dataset from Kaggle.



> Note: The dataset file is not included in this repository.

> To run the project, download the dataset and place it in the project folder.



Expected dataset file:



```text

mbti\_1.csv

```



\---



\## How to Run



1\. Install the required Python libraries:



```bash

pip install pandas numpy matplotlib scikit-learn

```



2\. Place the dataset file in the project folder.



3\. Run the notebook or Python script in VS Code.



\---