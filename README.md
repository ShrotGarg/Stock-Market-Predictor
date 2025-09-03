# Stock-Market-Predictor
It's a simple AI Stock Market Predictor that simulates buying and selling stocks from a specified list using a model that has been trained using backdata.
The model trains itself on the backdata, getting a general sense of what stocks have been performing well and how they react to market changes.

It then uses this data to utilize a balance of 10,000 to simulate the buying of stocks which it believes will increase in the upcoming days.
It saves a CSV file of the stocks that have been bought and also sends a summary to your email about the stocks you bought, the date they should be sold, and the price you bought them at.

The sell date it recommends are the days when you will be able to simulate selling the stock for hopefully a net profit.
The model isn't perfect and I am going to add other features like looking at PE and PEG ratios along with cash flow and reported earnings to ensure that the model is accurate.
