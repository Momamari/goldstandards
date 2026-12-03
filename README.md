# Repo to generate probabilistic goldstandards using crowd-kit based on event annotations and comparing those with a manual goldstandard and predictions based on the event classifier

## Codes

- includes 5 notebooks
    - [00_clean_event_data.ipynb](codes/00_clean_event_data.ipynb): Reads in the event annotations including two annotation collections and one goldstandard and extracts relevant information for generating the probabilistic ground truths
    - [01_generate_gold.ipynb](codes/01_generate_gold.ipynb): Treats the extracted information to generate probabilistic gold truths and generates confusion matrices and f1-scores
    - [02_compare_golds_predicitions.ipynb](codes/02_compare_golds_predicitions.ipynb): Matches the prediction spans from the event classifier with the spans from the gold truths and generates confusion matrices and f1-scores
    - [03_prepare_for_training](codes/03_prepare_for_training.ipynb): Event-classifier expects data in a certain structure. We prepare the prob. gold standards and replace the labels in event dataset with gold standards label. Resulting training sets are saved to ´/data/new_training_data/261126_gold_{column}.json´
    - [04_compare_test_golds](codes/04_compare_test_golds.ipynb): Works in a similar logic as ´02_compare_golds_predicitions´: We load predictions and gold labels, retrieve comparable items and calculate per tag f1 scores and text-model-f1-scores
    

## Data

- data (dir)
    - input: includes basic (raw) files e.g. event annotation data and original training splits
    - new_training_data includes json for each gold standard (all same size) for model training in the expected data structure (produced in notebook 3)
    - output: includes (1) a dir for each text that 
    includes probabilistic goldlabels in comparison, table with differences and table for comparison with predictions and (2) prediction_comparison_trained containing the per tag confusion matrices from notebook 4 (comparing each model against each gold set)
    - tables: cleaned data tables and tables relevant for prob. ground truth generation that include e.g. item ids
    - plaintexts: original texts
    - results_classifier: for each text predictions from event classifier



## Execution
- see requirements.txt
- Executed with Python 3.15.2