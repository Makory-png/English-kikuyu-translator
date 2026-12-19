# English–Kikuyu Translator (NLLB-200)

A fine-tuned **NLLB-200** neural machine translation model for **English → Kikuyu** translation, trained on a domain-specific agriculture dataset.

## Overview
While fine-tuning the base NLLB-200 model on a small agriculture dataset, validation loss stopped improving and began rising after epoch 3 even as training loss continued to drop—a clear sign of overfitting. To prevent memorization, I monitored training and validation loss side by side, implemented **early stopping** (ending training at epoch 5), and restored the best checkpoint (**validation loss: 2.05**).

## Results

| Metric | Base Model | Fine-Tuned Model |
| :--- | :---: | :---: |
| **BLEU** | 9.84 | **16.43** |
| **chrF** | 35.46 | **43.83** |

## Repository Contents
* `English_to_Kikuyu_Translator_Groupwork.ipynb` — Training, early stopping, and evaluation notebook.
* `English-Kikuyu dataset.xlsx` — Agriculture parallel dataset used for fine-tuning.

## Key Takeaway
Tracking validation loss throughout training—not just at the end—is essential on small datasets. In the long term, expanding the dataset with more varied examples is the strongest way to improve generalization.

## Author
**Jury Makori Maranga**  
BSc. Statistics and Data Science, Strathmore University
