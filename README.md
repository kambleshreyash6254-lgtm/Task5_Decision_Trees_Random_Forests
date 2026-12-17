Task 5: Decision Trees and Random Forests

Elevate Labs – AI & ML Internship

Dataset

Heart Disease Dataset (heart.csv)

What I Did

1. Loaded the dataset and checked for missing values and duplicate records
2. Removed duplicate records and prepared the dataset
3. Split the data into training and testing sets (80/20)
4. Built a Decision Tree Classifier
5. Visualized the Decision Tree using Graphviz
6. Analyzed overfitting by comparing different tree depths
7. Trained a Random Forest Classifier with 100 trees
8. Compared both models using accuracy and 5-fold cross-validation
9. Plotted feature importance to identify the most important features

Results

Model	Train Accuracy	Test Accuracy
Decision Tree	100%	80.33%
Pruned Decision Tree (Depth 3)	85.89%	80.33%
Random Forest	100%	75.41%

Cross-Validation Results (5-Fold)

Model	Mean Accuracy
Pruned Decision Tree	79.5%
Random Forest	82.8%

Key Findings

* The full Decision Tree achieved 100% training accuracy but showed overfitting on test data.
* Limiting the tree depth to 3 reduced training accuracy while maintaining 80.33% test accuracy.
* Random Forest achieved 75.41% test accuracy.
* Random Forest performed better in cross-validation, with an average accuracy of 82.8%.
* Chest pain type (cp) was the most important feature, followed by maximum heart rate (thalach), major vessels (ca), and oldpeak.
* Cross-validation provides a more reliable comparison of model performance across different data splits.

Tools

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Graphviz, Jupyter Notebook

Author

Shreyash Kamble

Interview Questions

1. How does a Decision Tree work?
    A Decision Tree is a supervised machine learning algorithm used for classification and regression. It splits data into smaller groups based on feature values. Each internal node represents a decision, each branch represents an outcome, and each leaf node represents the final prediction.
2. What is Entropy and Information Gain?
    Entropy measures the impurity or uncertainty in a dataset. Information Gain measures the reduction in entropy after splitting the data using a particular feature. A Decision Tree selects the feature with the highest Information Gain when using this criterion.
3. How is Random Forest better than a single Decision Tree?
    Random Forest combines multiple decision trees to make predictions. It generally reduces variance, improves generalization, and is less prone to overfitting than a single unrestricted Decision Tree.
4. What is overfitting and how do you prevent it?
    Overfitting occurs when a model learns the training data too closely, including noise. It performs well on training data but poorly on unseen data. We can prevent it using maximum depth, pruning, minimum samples per split, minimum samples per leaf, and cross-validation.
5. What is Bagging?
    Bagging stands for Bootstrap Aggregating. It trains multiple models on different randomly sampled subsets of the training data and combines their predictions. Random Forest uses bagging to reduce variance and improve stability.
6. How do you visualize a Decision Tree?
    A Decision Tree can be visualized using Scikit-learn’s plot_tree() or Graphviz’s export_graphviz(). Visualization helps us understand the decision-making process, feature splits, and final predictions.
7. How do you interpret Feature Importance?
    Feature importance indicates how much each feature contributes to the model’s predictions. In Random Forest, we can access it using model.feature_importances_. A higher value indicates greater contribution to reducing impurity. It does not necessarily indicate causation.
8. What are the pros and cons of Random Forests?
    Advantages: Reduces variance, handles complex relationships, supports classification and regression, and provides feature importance.
    Disadvantages: Requires more memory and computation, can be slower than a single Decision Tree, and is less interpretable.
