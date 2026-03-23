# Policy Q&A Bot

A simple question-answering system that searches three company policy documents 
and returns the most relevant answer to any question you ask.

## What this project does

- Reads three policy documents: Leave Policy, IT Policy, and Travel Policy
- Converts text into numerical vectors using TF-IDF
- Finds the most relevant answer using cosine similarity
- Shows which document the answer came from
- Returns a fallback message if no relevant answer is found

## Files in this repository

| File | Description |
|------|-------------|
| `Simple_Policy_QA_Bot.ipynb` | Main notebook with all code and explanations |
| `leave_policy.txt` | Leave policy document |
| `it_policy.txt` | IT policy document |
| `travel_policy.txt` | Travel policy document |

## How to run

1. Open the notebook in Google Colab
2. Upload all three `.txt` files to the `/content/` folder
3. Run all cells from top to bottom

## Libraries used

- scikit-learn
- numpy

All libraries are free and pre-installed in Google Colab.

## Example
```
Question: How many paid leaves do employees get?
Answer  : Employees are entitled to 15 paid leaves per year.
Source  : Leave Policy
```