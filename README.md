# Capstone

There is no need for an activation function because the goal of the model is to predict a real number of sales. When working with classification problems, an activation function is needed so that the data can be expressed as a non-linear line. Since this is a regression problem, a linear line is what we are looking for.




With hidden layers set to 32 and 16, it had an MAE of around 6.62. With hidden layers at 128 and 64, it was at a 6.85. I believe that the worse performance comes from the hidden layers overfitting to the noise. We've done projects in the class before where this scenario was visualized, and I believe the same thing is happening here.





After adding the poor training set, the reported MAE is 6.70. While it isn't better than Linear Regression with Weekday OHE, it is very close to being the best model I had for this problem.






Model/Method	MAE (Units Off)
0	Linear Regression with Weekday OHE	6.586635
1	Neural Network (Keras Dense)	6.700431
2	2.3 Seasonal Naive	8.993592
3	2.2 Naive	14.248566
4	Linear Regression (m * day + c)	14.578890
5	2.1 Average	28.588892






The neural network did not win. The final table shows that the Neural Network was around .12 MAE behind the Linear Regression with Weekday OHE. However, this difference is pretty much negligible. If the noise limit is around 6.4, both models are functioning within an acceptable variance. Therefor, I would say that the real reason the Linear Regression model is better is because the neural network has a higher likelyhood of overfitting.

What I gave the model was much more important than the type of model I used. When the models lacked the ability to understand the weekly cycle, they had no chance of getting close to the noise floor. Give them that knowledge, and they get incredibly close.

On a real project, I would spend more time making sure that my algorithm has all of the required data to get the best result the first time. In this example, the models that didn't have the weekly cycle data performed very poorly. Once given the information, they performed well. All that I had to do was give it the information.

Using a neural network wasn't necessary for this project. However, neural networks are capable of completing projects that linear regression models are not, such as the image classifer projects we've done in class. When the data becomes too complex or the features are hard to create by yourself, neural networks are the way to go.

Unstructured data, such as audio and video, cannot be processed with a linear function. An overabundance of data, where a machine must make millions of observations, is best handled with a deep neural network that can learn on its own.
