Mushroom Dataset Analysis



Amber Hilton

INFO 287: Problem Solving with Data

Dr. Souvick Ghosh




















Research Problem Proposed Solution 
While morphology alone is no longer the prevailing method for mycological identification, there is still a need for a heuristic for hobbyists and foragers. To investigate a potential link between physical characteristics and poisonousness or edibility, I propose an exploration the association between morphology and poisonousness /edibility and whether poisonousness/edibility can be predicted based on these traits.

Proposed Solution
To investigate this relationship, I will apply statistical methods and supervised machine learning to the UCI Mushroom Dataset. My analysis will focus on the following research questions:
1.Is there a statistically significant relationship between mushroom morphology and edibility? 
2. Can mushroom edibility or poisonousness be predicted by morphology? 
3. Can a machine learning model accurately predict mushrooms as edible or poisonous based on morphology. 

Data Analysis and Algorithm 
Data was loaded using pandas.read_csv() with na_values[‘?’] to handle missing values. Data was verified using df.head() to see first rows, df.shape() to see dimensions and df.isnull().sum() to return a Boolean phrase about the presence of missing values. Data was then cleaned using dropna() to remove null data column.
























Data Visualization was performed before one-hot encoding to maintain feature and target labels















Outcome or target variable is mushroom edibility encoded as 1 = poisonous 0 = edible and the predictor variables (features) are all remaining morphological features such as cap shape, gill attachment, color). 

 

These were then transformed into one-hot encoded binary variables using the get.dummies 
function. 







Chi square was initially performed to assess if there was a significant relationship between each feature variable and the target. 


























Logistic regression was selected as the primary method of analysis because the target variable is binary and categorical. 















Each categorical variable paired with the target variable relationships were explored though creation of for loops to: display frequency countplots, create crosstabs, for calculating chi square independence tests and Cramer’s V values to determine strength of association.

















Below are the equations for data analysis applied the dataset:


Logistic Regression Equation: Y=P(x)=e^(β_0+β_1 x)/(1+e^(β_0+β_1 x) )


Chi 2 Equation: 


Cramer’s V:

Visuals, besides count plots, include Cramer’s V heatmap and logistic regression confusion matrix. I attempted to create a sigmoid function to visualize the regression equation of the model, but I reached the limits of knowledge and ability. 












Confusion matrix was used to evaluate the model which showed that predicted classifications matched actual classifications perfectly in the test. 



















Key observations include, odor is the strongest differing factor between edible and poisonous mushrooms. Several features had little to no relationship with edibility such as spore print color and cap surface. This suggests that not all morphological features have predicative value. The visualizations indicated there was a strong separation between edible and poisonous mushrooms, notably for the odor feature. The confusion matrix, which compared the correct vs. incorrect predictions of the model also showed no misclassifications.

Peer review made note of the lack of analysis included in the presentation. I decided to use the larger dataset and included the chi-squared and logistic regression analysis here. I also addressed the limitations of the study within my written report which were not included in my initial presentation. 

Limitations: The research question required domains of analysis that were beyond the scope of what we covered in class and as much as I enjoyed the exploration, I have doubts that I provided a thorough exploration or correct analysis. Further limitations are the of limited species representation within the dataset, lack of classification for mushroom age/life cycle stage, and lack of DNA sequencing data. 


