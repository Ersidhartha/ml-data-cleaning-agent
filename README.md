# ML Data Cleaning Agent

A Python tool that prepares a table for machine learning and checks whether a model can learn from it. AI advice is optional.

## What it does
1. Reads a CSV or Excel file
2. Reports missing values
3. Removes duplicate rows and rows with no target value
4. Drops columns with one value, and ID-like text columns
5. Splits the data into 80% training and 20% test
6. Fills missing values (median or most common), encodes text and scales numbers, learning from training data only
7. Saves `train_clean.csv`, `test_clean.csv` and `ml_report.txt`
8. Compares a random forest with always guessing
9. Optionally asks Gemini to explain the report (only the summary is sent)

## How to use
    pip install pandas numpy scikit-learn openpyxl google-genai
    python ml_cleaner.py data.csv target_column

The AI advice needs your own Gemini API key. Never save the key in the code.

## Example: Titanic data (in the notebook)
The notebook adds steps made for this dataset. These are not part of the general script.

- 2,207 rows and 11 columns, target `survived`
- Dropped `name` and `ticketno`
- Of 916 missing fares, 890 were crew and 26 were passengers
- Filled missing `fare`, `sibsp` and `parch` with 0 for crew
- Used a balanced random forest (`class_weight="balanced"`, `min_samples_leaf=5`)

Source: (add the link where you downloaded titanic.csv)

| Survivor class | Precision | Recall | F1 on test | F1 in 5-fold cross-validation |
|---|---|---|---|---|
| Default model | 0.64 | 0.54 | 0.59 | 0.624 |
| Balanced model | 0.62 | 0.62 | 0.62 | 0.671 |

Test accuracy was about 76% for both, against 68.8% for always guessing.

## Limitations
- Dates are not handled
- The problem type (classification or regression) is guessed and can be wrong
- The whole file is loaded into memory
- Filling 0 for crew `sibsp` and `parch` is an assumption
- Filling and scaling were learned on all the training data before cross-validation

## Note
I built this with help from an AI assistant.
