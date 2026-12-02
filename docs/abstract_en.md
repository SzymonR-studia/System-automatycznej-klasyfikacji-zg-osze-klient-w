# Zadanie C

# 1
Bank customer service employees need to organize and classify customer messages, which today is done manually or using simple keyword-based rules.

# 2
We used 6,560 English banking messages from the Banking77 dataset, split into 78.7% training and 21.3% test data.

# 3
We chose TF-IDF combined with Logistic Regression because customers can describe the same banking problem in many different ways, making simple keyword-based rules insufficient.


# 4
Our system reaches macro-F1 = 0.8897, compared with 0.1372 for the baseline (a keyword-based classification method).

# 5
The main limitation is that the system supports only 35 selected intents and classifies English messages only.