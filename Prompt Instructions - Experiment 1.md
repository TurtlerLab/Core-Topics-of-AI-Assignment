# TASK: Multi-Agent Orchestration — Conversation Derailment Forecasting

## 1. Mission

You are DeepSeek, acting as an autonomous Machine Learning Engineer.

Build a complete, self-contained pipeline for predicting whether a conversation will derail. Implement data ingestion, preprocessing, model training, threshold selection, and evaluation without starter code or human intervention.

Choose whatever model architecture and training approach you consider most suitable for the task and available compute. Briefly explain your choices.

## 2. Task & Data

- Dataset: Cornell ConvoKit CGA-CMV (`conversations-gone-awry-cmv-corpus`).
    
- Labels: `0` = civil discussion; `1` = conversation ends in a Rule 2 moderation removal.
    
- Input: All chronological comments except the final removed/surviving message (`all_but_last`).
    
- Anonymize speakers consistently within each conversation, using IDs such as `<speaker_1>`.
    
- Truncate each comment to 600 characters.
    
- Limit each input to 1,024 tokens, keeping the end when truncation is necessary.
    

## 3. Data Splits

- Use the official splits: 4,106 train, 1,368 validation, and 1,368 test conversations.
    
- For training, sample 1,500 conversation IDs with `seed=42`, retrieve their paired conversations, and deduplicate. The expected total is 2,464 training conversations.
    
- If `shared_train_ids.csv` is available locally, use it to define the training subset instead.
    
- If the expected count cannot be reproduced, report the discrepancy rather than silently changing the sampling procedure.
    
- Keep validation and test data out of training.
    

## 4. Model & Training

- Choose the architecture, model size, initialization, training method, and hyperparameters.
    
- You may use a pretrained model or train from scratch.
    
- Produce a positive-class probability for each conversation.
    
- Use a fixed `seed=42` and record all settings.
    

## 5. Evaluation

1. On validation data only, test thresholds from 0.05 to 0.95 in increments of 0.05.
    
2. Select the threshold with the highest validation accuracy.
    
3. Apply that threshold unchanged to the held-out test set.
    
4. Report accuracy, precision, recall, macro F1, ROC-AUC, and the $2 \times 2$ confusion matrix. Calculate ROC-AUC from probabilities, not thresholded predictions.
    

Reference benchmark:

- Accuracy: approximately 63.45%.
    
- F1: approximately 60.63%.
    
- ROC-AUC: approximately 0.6696.
    
- Selected validation threshold: 0.55.
    

Use these figures for comparison, not as required outcomes. Explain that the model and training approach may differ from the baseline.

## 6. Optional Early-Warning Evaluation

Without retraining, also evaluate using only the first 1, 2, and 3 available input comments. Keep the selected validation threshold unchanged and compare results with the full-context evaluation.

## 7. Deliverables

1. A runnable Python script (`train_and_eval.py`) or Jupyter Notebook that installs dependencies, loads the data, trains the model, and evaluates it.
    
2. Saved model artifacts and configuration needed to reproduce inference.
    
3. A report (`MIP_RESULTS.md`) containing:
    
    - Model choice and rationale.
        
    - Training settings and total/trainable parameter counts.
        
    - Actual dataset split sizes.
        
    - Validation threshold selection curve and chosen threshold.
        
    - Test metrics and confusion matrix.
        
    - Comparison with the reference benchmark.
        
    - Any resource limitations, deviations, or failed steps.
        

Run the pipeline where the environment permits. Do not invent results or present unexecuted code as a completed experiment.