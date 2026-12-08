# Decision Tree — Lujain Aljuraybia

CS432 · Second Algorithm

Open `Decision_Tree_Banknote.ipynb` and run all cells in order. Use the team's unscaled `train_data.csv` and `test_data.csv` from this repository. In Colab, upload these two files when prompted. Locally, keep both CSVs in the notebook working directory and install pandas, scikit-learn, matplotlib and Jupyter.

The notebook contains training, held-out testing, five-fold stratified cross-validation on training data only, tree visualization and result export. It uses `DecisionTreeClassifier(criterion="entropy", random_state=42)` and preserves the team's existing split.

| Measure | Recorded result |
|---|---:|
| Training / test samples | 1,078 / 270 |
| Training accuracy | 100.00% |
| Test accuracy, precision, recall, F1 | 100.00% |
| Five-fold CV mean accuracy | 98.42% |
| CV standard deviation | 0.63 percentage points |
| Tree depth / leaves | 7 / 19 |

Precision, recall and F1 treat Class 1 as positive. The test confusion matrix is `[[148, 0], [0, 122]]`. Perfect accuracy applies to this test split; it does not guarantee perfect performance on future data.

Running the notebook exports `decision_tree.png`, `confusion_matrix.png`, `decision_tree_results.json`, `decision_tree_predictions.csv` and `Decision_Tree_Results.zip`. Evaluation outputs and figures from the student's Colab notebook are retained. Upload/download widget outputs and personal notebook metadata were removed; file handling also supports a local Jupyter session. Model training and evaluation code are unchanged.

## Sources and acknowledgments

- Dataset: https://archive.ics.uci.edu/dataset/267/banknote+authentication
- Decision Trees: https://scikit-learn.org/stable/modules/tree.html
- Cross-validation: https://scikit-learn.org/stable/modules/cross_validation.html
- Data preparation: Jumanah's team contribution.
- Code and explanatory text prepared with ChatGPT assistance and executed by the student in Colab.
