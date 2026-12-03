# titanic-survival-ml
Predicting Titanic survival with Python, pandas and scikit-learn: data cleaning, random forest and model evaluation.

# Titanic Survival: Data Preparation and Baseline Model

## Goal
Prepare the Titanic data for machine learning and check whether a model can predict `survived` better than guessing.

## Data
- 2,207 rows and 11 columns
- Source: (add the link where you downloaded titanic.csv)

## What I did
- Dropped `name` and `ticketno`, which mainly identify a person or ticket
- Found 916 missing fares: 890 were crew and 26 were passengers
- Filled missing `fare`, `sibsp` and `parch` with 0 for crew
- Split the data into 80% training and 20% test
- Filled other missing values, encoded text and scaled numbers using training data only

## Results (test data)
| Model | Accuracy |
|---|---|
| Always guess the most common class | 68.8% |
| Random forest (default) | 76.0% |
| Random forest (balanced) | 76% |

## Survivor class (`yes`)
| Model | Precision | Recall | F1 on test | F1 in 5-fold cross-validation |
|---|---|---|---|---|
| Default | 0.64 | 0.54 | 0.59 | 0.624 +/- 0.027 |
| Balanced | 0.62 | 0.62 | 0.62 | 0.671 +/- 0.016 |

The balanced model uses `class_weight="balanced"` and `min_samples_leaf=5`. It found more survivors, with slightly lower precision.

## Limitations
- Using 0 for crew `sibsp` and `parch` is an assumption; their family details may not have been recorded
- One test split, which was also looked at while comparing the two models
- Filling and scaling were learned on all the training data before cross-validation

## Next steps
- Put preprocessing and the model in one `Pipeline` for cross-validation
- Compare with logistic regression

## How to run
Install `pandas`, `numpy`, `scikit-learn` and `google-genai`. Set the file name and target column in the code, then run it. The AI advice is optional and needs your own Gemini API key. Never save the key in the code.

## Note
I built this with help from an AI assistant.
