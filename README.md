

</head>
<body>

<div class="container">

<h1>Salary Prediction using Machine Learning</h1>

<p>
This project predicts employee salaries using 
<span class="highlight">Multiple Linear Regression</span> 
with Machine Learning techniques.
</p>

<hr>

<h2>📌 Project Overview</h2>

<p>
The main objective of this project is to predict salaries based on different employee features such as:
</p>

<ul>
<li>Years of Experience</li>
<li>Education</li>
<li>Job Role</li>
<li>Location</li>
<li>Skill Level</li>
</ul>

<p>
The project uses the 
<b>Linear Regression Algorithm</b> 
from Scikit-learn for prediction.
</p>

<hr>

<h2>📌 Technologies Used</h2>

<ul>
<li>Python</li>
<li>NumPy</li>
<li>Pandas</li>
<li>Scikit-learn</li>
<li>Machine Learning</li>
</ul>

<hr>

<h2>📌 Libraries Used</h2>

<div class="code-box">
<code>
import numpy as np
import pandas as pd

from sklearn.model_selection import train_test_split

from sklearn.linear_model import LinearRegression

from sklearn.metrics import mean_squared_error, r2_score
</code>
</div>

<h3>Explanation</h3>

<ul>
<li><b>NumPy:</b> Numerical operations</li>
<li><b>Pandas:</b> Data preprocessing and analysis</li>
<li><b>train_test_split:</b> Splits dataset into training and testing data</li>
<li><b>LinearRegression:</b> Machine Learning model</li>
<li><b>mean_squared_error:</b> Calculates prediction error</li>
<li><b>r2_score:</b> Measures model accuracy</li>
</ul>

<hr>

<h2>📌 Creating Class</h2>

<div class="code-box">
<code>
class SalaryPrediction:
</code>
</div>

<p>
A class is used to organize the complete Machine Learning workflow.
</p>

<hr>

<h2>📌 Constructor Method</h2>

<div class="code-box">
<code>
def __init__(self, file_name):

    self.file_name = file_name

    self.df = None

    self.model = LinearRegression()
</code>
</div>

<h3>Explanation</h3>

<ul>
<li>Initializes dataset file</li>
<li>Creates empty dataframe</li>
<li>Initializes Linear Regression model</li>
</ul>

<hr>

<h2>📌 Loading Dataset</h2>

<div class="code-box">
<code>
self.df = pd.read_csv(self.file_name)
</code>
</div>

<p>
The dataset is loaded using Pandas DataFrame.
</p>

<hr>

<h2>📌 Data Preprocessing</h2>

<p>
Machine Learning models cannot understand categorical values directly.
So categorical columns are converted into numerical values using mapping techniques.
</p>

<div class="code-box">
<code>
self.df['Education'] = self.df['Education'].map({

    'Bachelors':0,

    'Masters':1,

    'PhD':2

})
</code>
</div>

<hr>

<h2>📌 Feature and Target Selection</h2>

<div class="code-box">
<code>
X = self.df.iloc[:, :-1]

y = self.df.iloc[:, -1]
</code>
</div>

<h3>Explanation</h3>

<ul>
<li><b>X:</b> Independent variables (Input Features)</li>
<li><b>y:</b> Dependent variable (Salary)</li>
</ul>

<hr>

<h2>📌 Train Test Split</h2>

<div class="code-box">
<code>
train_test_split(

    X,

    y,

    test_size=0.3,

    random_state=42

)
</code>
</div>

<h3>Explanation</h3>

<ul>
<li>70% data used for training</li>
<li>30% data used for testing</li>
<li>random_state ensures same output every run</li>
</ul>

<hr>

<h2>📌 Model Training</h2>

<div class="code-box">
<code>
self.model.fit(X_train, y_train)
</code>
</div>

<p>
The Linear Regression model learns patterns from training data.
</p>

<hr>

<h2>📌 Prediction</h2>

<div class="code-box">
<code>
y_train_pred = self.model.predict(X_train)

y_test_pred = self.model.predict(X_test)
</code>
</div>

<p>
Predictions are generated for training and testing datasets.
</p>

<hr>

<h2>📌 Model Evaluation</h2>

<h3>Root Mean Squared Error (RMSE)</h3>

<div class="code-box">
<code>
np.sqrt(mean_squared_error(
    y_test,
    y_test_pred
))
</code>
</div>

<p>
RMSE measures prediction error.
Lower RMSE indicates better model performance.
</p>

<hr>

<h2>📌 R² Score</h2>

<div class="code-box">
<code>
r2_score(
    y_test,
    y_test_pred
)
</code>
</div>

<h3>Explanation</h3>

<ul>
<li>R² Score = 1 → Perfect Prediction</li>
<li>R² Score = 0 → Poor Prediction</li>
<li>Higher R² Score means better accuracy</li>
</ul>

<hr>

<h2>📌 Machine Learning Workflow</h2>

<ul>
<li>Import Libraries</li>
<li>Load Dataset</li>
<li>Data Preprocessing</li>
<li>Feature Selection</li>
<li>Train Test Split</li>
<li>Model Training</li>
<li>Prediction</li>
<li>Model Evaluation</li>
</ul>

<hr>

<h2>📌 Sample Workflow</h2>

<div class="code-box">
<code>
obj = SalaryPrediction("salary_data.csv")

obj.load_data()

X_train, X_test, y_train, y_test =
obj.preprocess_data()

obj.train_model(X_train, y_train)

obj.evaluate_model(
    X_train,
    X_test,
    y_train,
    y_test
)
</code>
</div>

<hr>

<h2>📌 Advantages of Salary Prediction System</h2>

<ul>
<li>Helps HR departments estimate salaries</li>
<li>Reduces manual effort</li>
<li>Improves hiring decisions</li>
<li>Provides accurate salary prediction</li>
<li>Useful for business analytics</li>
</ul>

<hr>

<h2>📌 Future Improvements</h2>

<ul>
<li>Deploy using Streamlit or Flask</li>
<li>Add Deep Learning models</li>
<li>Improve prediction accuracy</li>
<li>Add real-time salary prediction dashboard</li>
<li>Use larger datasets</li>
</ul>

<hr>

<h2>🎯 Conclusion</h2>

<p>
This project demonstrates how Machine Learning can predict salaries using Multiple Linear Regression.
</p>

<p>
The project covers:
</p>

<ul>
<li>Data Preprocessing</li>
<li>Machine Learning Workflow</li>
<li>Linear Regression</li>
<li>Model Evaluation</li>
<li>Prediction System</li>
</ul>

<p>
This project is useful for beginners learning Machine Learning and Data Science.
</p>

<div class="footer">
Made with ❤️ using Python and Machine Learning
</div>

</div>

</body>
</html>
