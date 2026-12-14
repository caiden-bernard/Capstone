# Capstone

There is no need for an activation function because the goal of the model is to predict a real number of sales. When working with classification problems, an activation function is needed so that the data can be expressed as a non-linear line. Since this is a regression problem, a linear line is what we are looking for.

With hidden layers set to 32 and 16, it had an MAE of around 6.62. With hidden layers at 128 and 64, it was at a 6.85. I believe that the worse performance comes from the hidden layers overfitting to the noise. We've done projects in the class before where this scenario was visualized, and I believe the same thing is happening here.


After adding the poor training set, the reported MAE is 6.70. While it isn't better than Linear Regression with Weekday OHE, it is very close to being the best model I had for this problem.



