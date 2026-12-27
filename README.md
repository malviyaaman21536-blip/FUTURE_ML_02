# Support Ticket Triage (FUTURE_ML_02)
Classifies support tickets, tags priority with a reason, and sends unsure tickets to a person.

## Data
IT Service Ticket Classification dataset from Kaggle. Tickets after cleaning: 47837

## Method
NLTK tokenization, stop-word removal, TF-IDF and a comparison of three models.
Priority uses keyword rules because the data has no priority labels.

## Results
- Best model: Linear SVM
- Test accuracy: 85.9%
- Macro F1: 86.3%
- Auto-routed tickets: 85.1%
- Accuracy on auto-routed tickets: 92.2%

![Confusion matrix](outputs/confusion_matrix.png)
![Priority](outputs/priority.png)