**Exercise - Large Data Set with Pandas:**

In this exercise, you'll use Python to analyze data from the Italian supermarket chain Coop.

The goals for this exercise are:

* Work with a large dataset in Python
* Use pandas

This exercise is deliberately open-ended so that you can experiment with all of the tools available.

**Data**

Download the data [[here|www.michelecoscia.com/wp-content/uploads/2013/02/supermarket_data.zip]].

The data records the supermarket purchases of 60,366 customers between January 2007 and December 2011. More details, and a description of the data, can be found [[here|http://www.michelecoscia.com/?page_id=379]]. (Note: accessing this link from the intranet comes to a security warning page). The data is distributed as three space-delimited text files, in a zip archive. 

**Tasks**

Determine which customer spent the most, and which customer bought the most items. How much did they spend, in USD? Note that the prices are given in Euros (use `requests` to fetch the current exchange rate).

Compute the total spending for each customer, and make a histogram. Does a gamma distribution fit well? If not, try to find a distribution that does. Keep in mind that total spending is theoretically unbounded.

Analyze the network of customers and stores within short walking distance (say, less than 2500 meters). Are there any isolated customers or stores? Do spending habits differ for customers with few stores in walking distance? It may be helpful to use `networkx` here.
