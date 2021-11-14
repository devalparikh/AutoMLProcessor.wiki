## Big Picture

Enable ML Engineers / Data Scientists to use our platform and services to have a low code/code generation solution that saves hours of manual work when developing ML models. 

Users can upload datasets and perform pre-processing, training, validation, model selection, and deployment tasks using automated methods all from a friendly user interface.

## Core features

### Pre-Processing
* Import datasets
* Upload CSV
* View table of data
* Feature engineering
* Pick specific features
* Test train split
* Tokenize data
* Null values
* Unbalanced data

### Training
* ML Training Algorithms
* KNN, DT, RF, MLP, RNN
* More algorithms to plan

### Validation
* Generate Metrics
* Accuracy, Cross-Validation Folds, F1 score (precision and recall)

### Model Selection
* A collection of models for selection after metrics comparison

### Deployment
* Deploy to AWS Lambda function as usable endpoint
* Also consider other cloud providers

## User Experience
The user should be able to come in with their own dataset and be able to get up to speed very quickly in terms of understanding their data. 

The workflow should go in the following order:

1. User logs in and should be presented with a page to upload their data. 
2. User uploads dataset and is now presented with statistics of their data. This step should not be too overwhelming but should provide the user with a basic summary of their data such as frequency counts, range of data, prominent correlations, etc.
3. User should be prompted to click or scroll to the next step which is preprocessing.
4. User should see a variety of preprocessing toggles to be applied to their dataset which should show live changes to random data rows/columns for examples of outcome. 
- Example 1: user clicks the train test split which shows their dataset being randomly split into a ratio that they specify or a default value. 
- Example 2: user clicks on tokenize toggle button that shows a sentence being split up into an array of words that make up that sentence.

5. User should be able to advance to the training section of the application where they will be able to select what algorithm they would like to run and train their model on with their new preprocessed dataset. It would be nice to show them the use cases for each of the algorithms so they can select one to the best of their needs. It may also be a nice feature to add a way to show them estimated time of training required for each model type. User should also be able to select multiple models that they would like to produce from different algorithms. User should also be able to create their own Neural Networks or algorithms by some form of UI.

6. User should be able to have a dashboard page of their dataset's training progress across all their selected algorithms. They should be able to check the progress and results of all of their choices at one glance without having to navigate excessively. User should be able to look at all the metrics in more detail for each model that has been trained and be able to update parameters or retrain with other changes they wish to make. 

7. User should be able to have the option to deploy their model to an API through the click of a button. If they wish to have a working endpoint for their model, then the user should be able to click "Deploy Model" on their favorable one and be able to receive an endpoint through Lambda (or any other way) to use in their own projects.

8. User should now be able to go back to this dataset's progress and revisit any aspect of the progress from preprocessing to model selection. They should also have the ability to start a new pipeline for a different dataset that they wish to repeat these steps with. 

## Roadmap
* Stage 1: MVP (Computations happen on our local machines)
* Stage 2: Deployment (Computations happen on the cloud)
* Stage 3: Customers (Computations are done in individual instances per customer)### 