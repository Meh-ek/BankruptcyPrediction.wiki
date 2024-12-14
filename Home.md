Welcome to the BankruptcyPrediction wiki!
ABSTRACT
In this paper we discuss how machine learning can be used to accurately predict the bankruptcy
of Taiwanese companies. In the financial arena we have seen that machine learning to predict
bankruptcy has been proved as a very effective and efficient method. There are many works on
this particular topic. We delve deeper into this by taking a particular case of Taiwanese
companies from 1999 to 2009. We will be looking at the financial ratios of some of the
companies. How does the interaction of features and clustered based resampling inform accuracy
of bankruptcy prediction? Logistic regression, random forest and neural networks are used. From
this study we can see that the cluster-based resampling of the data addresses the minority class
which improves the accuracy of the model.

INTRODUCTION
Motivation
“A Bankruptcy judge can fix your balance sheet but cannot fix your company”. In the rising
world of Finance and Market, Corporate Bankruptcy poses a significant challenge to the
volatility of the sector’s environment. Prediction of such issues is a cornerstone of financial risk
analysis which especially supports stakeholders and regulatory bodies. With the rising
complexity, the world needs sophisticated tools that analyze expansive data and potential risks.
The country of Taiwan, characterized by Small-to-medium enterprises (SME’s), a key player in
the global economy predicting bankruptcy is especially relevant due to its significant
implications.
Research Question and Novelty
The Study addresses the question: How does the interaction of features and cluster based
resampling inform the accuracy of bankruptcy prediction?
Our study originally introduces a novel approach by combining feature interaction in Logistic
regression and Cluster Based Resampling with Random Forest. With traditional methods, we
shall handle imbalanced data emphasizing on the synergy enhancing the predictive accuracy of
the models.
Dataset
The dataset contains 6819 entries along with 96 features. The target variable Bankrupt? is a
binary variable. The features represent variable operational metrics. All numerical either
continuous or ratios. Activity ratios, Liquidity Ratios, Growth Metrics, Cash Flow metrics are
some of the broad categories of the features.
Methods utilised
To address the gaps we observed in our related literature and the data, we came up with 4
methods to cover the mentioned variables.
The methods we used include: Baseline Logistic Regression, Feature Interaction with Logistic
Regression, Clustering-based resampling and neural networks each having its own outcome
whether with or against our hypothesis.
Baseline logistic regression is an effective classification model that provides interpretable
results and is particularly useful for binary variables. It also works well with financial metrics
and provides probabilistic outputs. It helped us establish a reference accuracy and offered
pinpoint interpretation of the features that contributed to the accuracy.
Feature interaction allowed logistic regression to capture dependencies of the non-linear
interaction between models allowing the model to be more expressive. It improves the model
without increasing the complexity.
Clustering based resampling addressed the imbalance data where bankrupt firms were minority
avoiding biased/skewed results that favor the majority. It preserves the diversity within the
minority class and retains its representation.
Neural Networks excel at capturing non-linear relationships and complex patterns. They can
adjust their complexity via layers and nodes to fit the data better. It provides a flexible
framework enabling hidden patterns to shine.
We have considered various models and run a plethora of experiments to check which models fit
the best. It emphasizes the importance of matching model complexity to the dataset and
problems in front of us.

Major Findings and takeaways
Through the 4 models that we run, after thorough analysis, we made major observations.
1. Neural networks do not work on small datasets
2. Class imbalance majorly affects the data and requires heavy clustering with random sampling
3. Logistic Regression is not useful to find values for non-linear interaction between features
without feature interaction.
Ultimately, Cluster-based resampling with Random forest works the best and gives the best
outcomes for the underrepresented class 1 reducing the dominant effect of class 0 with clusters
and effectively increasing the accuracy in the prediction of the variable.
Related Literature
Prediction of a financial crisis has been a major game changer in recent times with the fast paced
world we live in. The advent of Machine Learning (ML) has further enhanced the precision and
capacity to analyze complex datasets. For the same, we have picked literatures related to the
decided dataset, Taiwan Bankruptcy data, focusing on critical contributions
- Haoming Wang’s work on undersampling methods for bankruptcy prediction
- Saumya Chaudhry’s work on exploration of ML-driven factor identification
1. Haoming Wang’s paper addresses the issue of class imbalance in bankruptcy datasets.
Given that bankrupt firms are severely outnumbered by non-bankrupt firms, the
discrepancy skews the predictive models towards the majority class, reducing overall
effectiveness of the model. The study highlights various such models that address this
issue and aim to balance the dataset by reducing the size of the majority class.
Despite the rather effective and robust analysis, the paper does not cover cluster-based
resampling which could potentially cause information loss. It focuses on traditional
models without displaying feature interaction that can significantly influence the
predictive accuracy and interpretation of the dataset.
2. Saumya Chaudhary’s paper, Using ML to Identify Factors Contributing to Bankruptcy,
emphasizes the interpretation capabilities of the machine learning models in identifying
critical predictors. The study provides insights into the most influential factors that affect
financial distress such as profitability ratios, leverage ratios etc.
However, the study’s focus on features overlooks the interplay between the features. The
feature ratios can reveal patterns of the dataset that an individual feature cannot. The
paper does not address the challenges of class imbalance, limiting its reliability.
Ultimate Integration
Both the paper highlight critical information yet miss out on important features, class imbalance
and feature integration. The synergy remains unexplored. Xu et al., 2005; Jain, 2010 suggest that
“Cluster-based methods can address class imbalance by grouping data points with similar
characteristics, preserving essential patterns while mitigating overfitting”.
The practical implications extend beyond model accuracy and recall. Both papers emphasize the
technical contributions but fail to connect their findings to broader economic policies. Hence
working on this in the future has a large scope by aligning technical advancements and
actionable recommendations
We aim to address the aforementioned gaps, minutely contributing to the vast field that integrates
Machine Learning and Economic policies offering both technical innovations and drafting
practical solutions for stability.
EXPERIMENTAL SETUP
Objective:
Aim: To compare and calculate how different methods of Machine Learning helped us improve
our efficiency on predicting bankruptcy in Taiwanese companies.
Focus of the Research:
● Baseline logistic regression was applied on an unbalanced dataset
● To improve the results of the model we applied interaction effects on the logistic
regression.
● Cluster based logistic regression was done to help us tackle the problem of the class
imbalance.
● At last, a neural network was trained to see if there can be relative improvement in the
model.
Dataset:
Taiwanese dataset is used in the research paper
1. Features (Independent Variable):
Financial ratios (ROA, Operating Ratios, Profitability Ratios)
2. Target Variable (Dependent Variable):
Bankrupt?: Binary variable taking values 1 and 0,
1 if bankrupt, 0 if non-bankrupt
3. Control Variable:
In this research paper we do not have explicit controlled variables as we do not have
categorical data like industry or the information on time.
Data Handling:
1. Missing Data: to handle the missing data, columns were dropped.
2. Feature Scaling:
StandardScalar was applied to standardise the features for the logistic regression and
Neural Network.
3. Train-Test split:
Used train-test split for the model the performance of the unseen data

Experiments
Experiment 1: Baseline logistic regression
For the research paper we trained a baseline logistic regression model which did not take the
imbalance into account.
The results were evaluated on the basis of Precision, Accuracy, Recall and F1 score. The
expected result was that it would provide us with poor performance for the minority class but the
performance of the majority class was fairly good.
Experiment 2: Feature interaction with Logistic Regression
Polynomial features command was used for the feature interaction which helped us capture the
relationship between the features. Logistic regression was applied on the modified data. Same
metrics were used as the Experiment 1 to evaluate the result.
For Experiment 2 the expected result was that the minority class metric improved relative to
Experiment 1.
Experiment 3: Clustering-Based Resampling for Imbalanced Data.
In this experiment, we applied K-means clustering to the minority class and resampled each
cluster so that we get a balanced dataset. After that we proceed with the Random forest classifier
to train the resampled dataset.
Experiment 4: Neural Network
Neural network was trained to see the accuracy of the bankruptcy prediction. Input layer
consisted of a number of features. In hidden layers, which had 32 nodes in the first layers with
ReLU activation. 16 nodes in the second layer. In the output layer there was just a single node
where sigmoid activation function was incorporated for binary classification. Due to class
imbalance the results have deteriorated as compared to the above experiments.
RESULTS
Baseline Logistic Regression Results and Interpretation:
In the Confusion Matrix, the variables True Negatives stand at 1306 whereas True Positives
stand at 6 showing the skewness of the dataset. As mentioned above, Bankruptcy is the major
variable and the matrix shows how the dataset is distributed. There were also false negatives and
false positives which might have affected the accuracy of the model further.
The Classification Metrics of Each Class:
Class 0: Representing the Non-Bankrupt Firms, has 97% Precision with 99% Recall and an F-1
Score of 0.98 which proceeds to show that the bankrupt firms were identified with high accuracy
reflecting a strong performance.

Class 1: Representing the Bankrupt Firms, has 30% Precision meaning only 30% of the
identified bankrupt firms were actually bankrupt, 14% Recall rate and a low 0.19 F-score
revealing the poor performance of the model for the minority class.
Overall Metrics include
Macro Average: 0.64 Precision, 0.56 Recall and 0.58 F-1 Score which is equally average across
both the classes revealing the below average performance of the minority class.
Weighted Average: 0.95 Precision, 0.96 Recall and 0.95 F-1 Score due to heavy distribution of
data skewed towards Class 0.
Why did it not work out?
Heavy Class Imbalance with Class 0 dominating the dataset skewing the result of the model.
With Logistic Regression being a probabilistic linear classifier, the bias and the non-linear
relationship between the features restricted it from balancing the model.
The models also being sensitive to outliers and lack of feature interaction underutilized the rich
information with a simple approach hence explaining the underperformance.
Feature Interaction:
Confusion Matrix Analysis:
In the table, the number of True Negatives is 1293 with True Positives being 13 but False
Positives at 20 and False Negatives at 38. The value of True negatives has gone down from the
previous model and false positives has increased by 6. This can show a difference in the
performance of the model.
The Classification Report:
For Class 0: Of firms predicted as non-bankrupt, 97% were predicted correctly, with a 98% recall
and a high F-1 Score of 0.98 indicating strong performance of the dominant class.
For Class 1: Of firms predicted to be bankrupt, 39% predicted were precise with only 25% recall
and a low F-1 Score of 0.31 highlighting the poor performance of bankrupt firms. There is still
significant improvement in this model’s class 1 performance compared to the Logistic
Regression model.
The Macro averages are lower reflecting the poor performance of Class 1 due to equal weight
distribution to both the classes. Weighted average is higher due to being dominantly driven by
Class 0. The model still struggles to correctly identify the bankrupt firms.
We have additional information over the Top Features with Coefficients.
Cash/Current Liability Cash Turnover Rate having the highest coefficient of 0.058544, indicates
the importance of liquidity in predicting financial health.
Fixed Assets Turnover Frequency and Allocation Rate/ Person suggest a high operational
efficiency playing a crucial role in interaction between the features.
Feature interaction captures dependencies among the metrics enriching the mode’s prediction
capabilities. Even if there is an improvement compared to the logistic regression as it enhances
the model’s ability to work with complex patterns; there are certain limitations to the model’s performance.

Why did it not work better?
Class Imbalance still remains a significant challenge reflected by the low recall rate of Class 1. It
still fails to capture the non-linear relationship between the features in the dataset. To enhance
the results further we ran another model to handle class imbalance and non-linear patterns of the
dataset.
Clustering-Based Resampling
Confusion matrix revealed 1308 True Negatives and 15 True Positives with 12 False Positives
and 29 False Negatives. The False predictions reduced compared to the previous model could be
due to the correction in class imbalance.
Classification Analysis
Class 0 revealed 98% precision, with 99% recall and an immensely high F1 Score of 0.98
making it the best performing model for the majority class.
Class 1 on the other hand revealed 56% accuracy with 34% correctly identified recall reflecting
continued difficulty in identification of bankrupt firms, and a moderate F1-Score of 0.42
showcasing heavy improvement from the first model. The performance still remains limited but
has improved significantly over the models and adjustments made.
Impact of the model towards betterment
The resampling preserved the diversity by grouping similar samples in clusters avoiding
redundant data points that might have arisen from simple overlapping methods improving the
model's performance.
Mitigating Class Imbalance represented a balance between the classes benefiting random forest
models leading to better precision and recall. The clusters also helped in identifying underlying
patterns and enhancing the relevance of the features.
Random Forest Effects
With its non-linear modeling it easily handles complex, non-linear relationships better than
logistic regression. It adapted the imbalance through cluster resampling and highlighted the
importance of feature interaction. Precision for Class 1 increase reflecting a reduction in false
positives, enriching the minority class representation.
Neural Networks
We also ran a 4th model to comprehensively understand the dynamics of our data. The model
was outperformed by the previous models which rejected our hypothesis of neural networks
having a better turnout. Following are the results:

Confusion matrix highlighted 1304 True Negatives and 7 True Positives with 16 False Positives
and 37 False negatives. The False values have increased and True values have reduced if not
significantly.
Classification Analysis showed
Class 0: 97% prediction precision with 99% recall and a an impressive high F1-score of 0.98
reflecting an excellent performance of the model placing it on the top for best performance for
Non-Bankrupt Firms
Class 1: Reflected 30% Precision with 16% recall rate and a disappointing F1-score of 0.21.
Overall Metrics showcase the accuracy is high at 96% largely due to the dominance of Class 0.
Macro Averages are lower and weighted averages are highly skewed.
With these values we can analyze the model’s performance
Due to class imbalance the minority class 1 was severely underrepresented leading to poor recall.
It also led to overfitting of the majority class and due to lack of extensive hyperparameter tuning,
the suboptimal settings contributed to poor performance.
Neural Networks also require large datasets to generalize effectively which the given dataset was
insufficient for.
The Final Question
Who Performed the best for Class 1?
Clustering based Resampling with Random Forest model performed the best for Class 1
based on all the metrics.
CONCLUSION
This study helped us understand how feature interaction and cluster based resampling can
improve the accuracy of the bankruptcy prediction. Baseline logistic regression provided
accuracy for the majority class but the recall and F1 score was significantly low for the minority
class. Feature interaction with logistic regression and cluster-based sampling with random forest
address the above problem. The findings suggested that there is significant improvement in the
models when we account for the minority class. In the neural network, the result deteriorated due
to the overfitting. This can be addressed by applying class weight or SMOTE for the
oversampling. We did not have enough information about the sectors that the companies can be
categorised into which limited our findings.
Hence with further understanding of the model, we dived into policy driven research in search of
the policies that can help in reducing the risk of bankruptcy in the corporate world. AI driven
mechanisms and government funded policies can significantly support the betterment of the
features and the precision of prediction with the models suggested and used.

POLICY RECOMMENDATION
From the study we saw that incorporating feature selection and cluster based resampling
improved the accuracy of predicting bankruptcy for Taiwanese companies. There are several
policy recommendations that one can apply to improve the firm's performance and increase the
prediction accuracy and power based on the features available and the models developed.
Establishing a Financial Stability Policy by AI-driven mechanism to detect early signs of
corporate bankruptcies helping in timely interventions. Due to the advanced machine learning
models and AI intelligence, using this improvement to the best of its capacity will certainly help
in preventing systemic risks enhancing Taiwan’s financially stable economy.
With Taiwan being an SME driven economy, mitigating the risk of SME rescue and resilience
can further support SMEs from high risk of bankruptcy. Collaborating with
SMEA(Administration), developing government-backed funding for financial assistance can
preserve the stability of such critical sectors.
Financial literacy and awareness policy to promote strategically learned planning among leaders
by organizing workshops, developing dashboards, reducing mismanagement and enhancing
resilience of the firms can help develop a robust system protecting against bankruptcy due to
highlighted features.
