# 🛢️ Choosing a Location for an Oil Well
Congratulations! You’ve completed the simulator course. Now it’s time to test your knowledge and tackle a new machine learning task independently.

Once you finish, submit your work for review. A reviewer will send feedback within a day. You’ll then need to revise your project and go through another round of review. It’s likely you’ll need to revise the case several times based on comments — that’s perfectly normal. The project is considered complete once the reviewer approves all revisions.

## 📌 Project Description
Let’s say you work for the extraction company GlavRosGosNeft. Your task is to decide where to drill a new oil well.

The typical steps for choosing a location are:

1. Collect characteristics of wells in selected regions: oil quality and reserve volume.

2. Build a model to predict the volume of reserves in new wells.

3. Select wells with the highest predicted values.

4. Identify the region with the highest total profit from the selected wells.

You’re provided with oil samples from three regions. The characteristics of each well in the region are already known. Build a model to determine which region will yield the highest profit. Analyze potential profit and risks using the Bootstrap technique.

## 🧭 Project Instructions
### 1. Load and prepare the data.
Explain your steps clearly.

### 2. Train and evaluate a model for each region:
- 2.1. Split the data into training and validation sets (75:25 ratio).

- 2.2. Train the model and make predictions on the validation set.

- 2.3. Save the predictions and actual values from the validation set.

- 2.4. Print the average predicted reserve and the model’s RMSE.

- 2.5. Analyze the results.

### 3. Prepare for profit calculation:
- 3.1. Save all key values for calculations in separate variables.

- 3.2. Calculate the minimum reserve volume needed for a well to break even. Compare this with the average reserve in each region.

- 3.3. Write conclusions for this stage of profit preparation.

### 4. Write a function to calculate profit based on selected wells and model predictions:
- 4.1. Select wells with the highest predicted values.

- 4.2. Sum the actual reserve volumes corresponding to these predictions.

- 4.3. Calculate profit for the total reserve volume.

### 5. Assess risks and profit for each region:
- 5.1. Apply the Bootstrap technique with 1000 samples to find the profit distribution.

- 5.2. Determine the average profit, 95% confidence interval, and risk of loss (loss = negative profit).

- 5.3. Write conclusions: recommend a region for drilling and justify your choice.

## 📊 Data Description
Geological exploration data for three regions is stored in the following files:

- /datasets/geo_data_0.csv

- /datasets/geo_data_1.csv

- /datasets/geo_data_2.csv

Each file contains:

- id — unique well identifier

- f0, f1, f2 — three features of the location (their meaning isn’t important, but they are significant)

- product — reserve volume in the well (in thousands of barrels)

## 💼 Business Conditions
- Only linear regression is suitable for model training (other models are not sufficiently predictive).

- For each region, 500 locations are explored, and 200 best wells are selected for development using machine learning.

- Budget for developing wells in a region: 10 billion rubles.

- Current price per barrel: 450 rubles. Since reserve volume is in thousands of barrels, each unit of product yields 450,000 rubles.

After risk assessment, only regions with less than 2.5% chance of loss should be considered. Among those, choose the region with the highest average profit.

Note: The data is synthetic. Contract details and field characteristics are confidential.

## 🧾 How Will My Project Be Evaluated?
Reviewers will assess your project based on the following criteria:

- How well you prepare the data for training

- Whether all steps in the instructions are completed

- Whether all business conditions are considered

- The quality of your conclusions and analysis

- Correct implementation of the Bootstrap procedure

- Whether a region is recommended for drilling and the justification is sound

- Avoidance of code duplication

- Code structure and cleanliness

Everything you need is in your cheat sheets and previous course notes.

Good luck! 🍀
