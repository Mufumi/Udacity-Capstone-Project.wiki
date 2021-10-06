Welcome to the Udacity-Capstone-Project wiki!

Hyperdrive Model Deploy documentation can be found in this [tutorial](https://github.com/Azure/MachineLearningNotebooks/blob/master/how-to-use-azureml/deployment/deploy-to-local/register-model-deploy-local-advanced.ipynb)

A tutorial on choosing the correct `primary_metric` can be found [here](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc)

A tutorial on choosing the correct `bandit_policy` can be found [here](https://docs.microsoft.com/en-us/python/api/azureml-train-core/azureml.train.hyperdrive.banditpolicy?view=azure-ml-py#definition)

An [article](https://towardsdatascience.com/regularization-in-machine-learning-76441ddcf99a) explaining regularization is, assisted in discussing the choice for the `regularization_strength` metric

An example of [deploying a model](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-deploy-and-where?tabs=python#define-a-deployment-configuration) on Azure will assist with handling the concepts and process.

Deploying a Hyperdrive experiment can be found [here](https://github.com/Azure/MachineLearningNotebooks/blob/master/how-to-use-azureml/ml-frameworks/scikit-learn/train-hyperparameter-tune-deploy-with-sklearn/train-hyperparameter-tune-deploy-with-sklearn.ipynb)

[Notebook](https://github.com/Azure/MachineLearningNotebooks/blob/master/how-to-use-azureml/deployment/deploy-to-local/register-model-deploy-local-advanced.ipynb) to local deployment. This is the notebook I primarily used for the experiment.

An [article](https://towardsdatascience.com/cross-validation-in-machine-learning-72924a69872f) explaining cross-validation is, assisted in discussing the choice for the `cross_validation` metric in the AutoML experiment

A [tutorial](https://github.com/microsoft/MLHyperparameterTuning) on saving best model
 
A tutorial on creating a more detailed [scoring script](https://docs.microsoft.com/en-us/azure/machine-learning/how-to-deploy-advanced-entry-script) when deploying models.

A [notebook](https://github.com/jwood803/AzureMLExamples/blob/master/Register%20and%20Deploy.ipynb) with a [Youtube tutorial](https://www.youtube.com/watch?v=5P9VjdaV8J4) describes how you can easily deploy a model on Azure. This is the source I used primarily to set up my model and deploy it.