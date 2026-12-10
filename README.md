# Practical_Application_Final_2

OVERVIEW

In this repository, I explored a dataset from Kaggle. My main goal for this project was to understand what factors make a car more or less expensive. As a result of my analysis, I provided clear recommendations to my client—a used car dealership—as to what consumers value in a used car. To accomplish the task, in these practical applications, I applied the CRISP-DM methodology . This methodology gives a process for working through a data problem.


DATA

This data is from Kaggle. The original dataset contained information on 3 million used cars. The provided dataset contains information on 426K cars to ensure the speed of processing. 


DELIVARABLES


After understanding, preparing, and modeling my data,  I write up a basic report that details my primary findings. My audience for this report is a group of used car dealers interested in fine-tuning their inventory.


REPORT

The original dataset had extreme outliers (vehicles priced at $0 and $135M) . After data cleaning, correlations became strong and meaningful. This demonstrates the importance of data quality in analysis.

After rigorous testing of multiple modeling approaches such as Linear Regression, Ridge Regression, Sequential Feature Selection approach, and Lasso models , I strongly recommend implementing the full 8-feature Ridge Regression model with alpha=50.0  for dealership's pricing operations. This model achieves the best balance of accuracy and stability with a test MSE of $77,616,447,. While the Sequential Feature Selection approach identified four core features and produced a simpler model, it resulted in a notably higher test MSE of $79,366,218. The full-feature Ridge, Lasso ($77,616,089 MSE), and Linear Regression ($77,616,123 MSE) models perform virtually identically, but Ridge's regularization provides the most robust protection against overfitting while maintaining all predictive features. The minimal gap between training MSE ($74.3 million) and testing MSE ($77.6 million) across all full-feature models demonstrates excellent generalization capability, meaning used cars dealerships  can confidently apply these predictions to new inventory without fear of systematic pricing errors.

Consumers overwhelmingly prioritize vehicle age and mileage above all other factors. All three models consistently identify year and odometer readings as the dominant value drivers, with nearly identical coefficients across models. Newer vehicles command approximately $4,530 more per year, while higher mileage reduces value by roughly $4,277 per unit. This remarkable consistency across all modeling approaches confirms these are the most reliable predictors of used car value. Used car dealers inventory acquisition strategy should heavily prioritize newer, low-mileage vehicles, as these will command premium prices and generate the strongest profit margins.

Transmission and fuel type represent the next tier of value drivers that significantly impact pricing. All multiple models show transmission type adding approximately $2,878 in value (likely favoring automatic transmissions), while certain fuel types decrease value by around $3,242 (possibly diesel or alternative fuels that are less popular in your market). I recommend to used car dealers focusing their inventory on vehicles with automatic transmissions and conventional fuel types , while being cautious about stocking vehicles with less common configurations unless they can acquire them at appropriately discounted prices.



