# Sensor-Simulator-dataset
iot sensors data analysis project

<p>This dataset contains sensor readings, operational metrics, and maintenance records from 500,000 simulated machines deployed in a futuristic smart factory environment. It includes:

30+ realistic machine types (e.g., CNC_Mill, Furnace, Robot_Arm, Laser_Cutter),
Core sensor data: temperature, vibration, sound, power, oil/coolant levels ,
Maintenance history and AI supervision fields ,
Machine-specific features like Laser_Intensity, Hydraulic_Pressure_bar, and more , 
Two target columns:
Remaining_Useful_Life_days (regression) , 
Failure_Within_7_Days (binary classification)</p>
<p>presents a comprehensive analysis and modeling pipeline built on the Factory Sensor Simulator dataset — a large-scale synthetic dataset designed to simulate machine behavior in a futuristic industrial environment. The process begins with exploratory data analysis (EDA), including dataset structure, missing value inspection, and key distributions. Target variables such as Remaining Useful Life (RUL) and Failure Within 7 Days are examined using histograms, bar plots, and a correlation heatmap. Machine-type-specific failure rates are also visualized to uncover high-risk categories.
<p></p>
A Random Forest Classifier is then implemented to predict whether a machine will fail in the next 7 days, achieving classification metrics like accuracy and confusion matrix results. To improve transparency, SHAP values are calculated and visualized to interpret the feature importance and contribution behind the model’s predictions.
<p></p>
Beyond classification, the notebook also includes a Random Forest Regressor for estimating the continuous target Remaining_Useful_Life_days. Regression performance is evaluated using metrics such as mean squared error and R² score.
<p></p>
Feature engineering is used to introduce binary flags such as High_Vibration and Low_Oil, enabling more interpretable rules and refined models. These engineered features are then analyzed for their relationship with machine failure.
<p></p>
To benchmark performance, the notebook compares the Random Forest model with XGBoost and LightGBM, two powerful gradient boosting frameworks, showcasing their relative classification accuracies.
<p></p>
Lastly, the notebook explores unsupervised learning via PCA (Principal Component Analysis) and KMeans clustering to segment machines into behavioral clusters based on sensor data. This adds an additional layer of insight into how different operational profiles may correlate with failure risks.</p>

<div align="left">
  <p><strong>visualizes the distribution of the target variable Remaining_Useful_Life_days using a histogram with a kernel density estimate (KDE). It helps reveal how machine lifespans are spread across the dataset, highlighting common lifespan ranges and potential outliers.</strong></p>
  <img src="images/RULplot.png" alt="Dashboarding2" style="max-width: 100%; height: auto;" />
</div>

<div align="left">
  <p><strong>a count plot to show the distribution of the binary target variable Failure_Within_7_Days. It helps visualize how many machines are expected to fail within the next 7 days versus those that are not, offering insight into class balance for classification tasks.</strong></p>
  <img src="images/failplot.png" alt="Dashboarding2" style="max-width: 100%; height: auto;" />
</div>

<div align="left">
  <p><strong>generates a correlation heatmap for all numerical features (excluding the target Failure_Within_7_Days). It visually highlights the strength and direction of relationships between features, helping identify multicollinearity or potential predictors for modeling.</strong></p>
  <img src="images/corr.png" alt="Dashboarding2" style="max-width: 100%; height: auto;" />
</div>

<div align="left">
  <p><strong>This section calculates and visualizes the average failure rate for each machine type by grouping the data and computing the mean of the Failure_Within_7_Days variable. The resulting bar chart highlights which machine types are most prone to failure within a 7-day window, aiding in risk assessment and maintenance prioritization.</strong></p>
  <img src="images/failrate.png" alt="Dashboarding2" style="max-width: 100%; height: auto;" />
</div>

<div align="left">
  <p><strong>This section uses SHAP (SHapley Additive exPlanations) to interpret the Random Forest model's predictions. It calculates SHAP values for the first 100 training samples and visualizes feature importance, showing which input variables most influence the model’s decision to predict a machine failure.</strong></p>
  <img src="images/plotshap.png" alt="Dashboarding2" style="max-width: 100%; height: auto;" />
</div>

<div align="left">
  <p><strong>This section applies dimensionality reduction using PCA to project the high-dimensional sensor data into two principal components. It then performs KMeans clustering to group machines into three distinct clusters based on their sensor profiles. The resulting scatter plot visualizes these clusters, helping uncover hidden patterns or operational groupings within the dataset.</strong></p>
  <img src="images/pcaplot.png" alt="Dashboarding2" style="max-width: 100%; height: auto;" />
</div>





