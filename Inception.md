# Project Inception / Planning Page

### **Process:** 
The project will be implemented using the waterfall method. This method is very suitable for us to work with the project since it needs to be well organized and perform it step-by-step.
Requirements, implementation, planning, testing, and maintenance. 

### Product Description Initial planning.:
-**Step one**: We'll search data for a selected region and a particular year(like temperature, rain, snow, fog, atmosphere gas, wind, sandstorms, dest and more..), then we will look for additional data for that area of the following year. 

-**Step tow**: We will try to predict the weather at a certain time of the following year, by the data of the previous year at the same time, and on the same day an hour and a half before the desired hour.

-**Step three**: Considered under these historical data, if we were able to predict the weather for the following year. If we were able to predict, we will try to predict the weather based on the current two previous years in the same area selected.

-**Step four**: Assuming that our algorithm has been able to predict, we will want to test it for another area.

### Risk Management:
- Incorrect reading or incorrect analysis of data.
- The inaccuracy of weather forecast.
- Incompatibility of the algorithm in a different region.

**how do we deal with them?**
- We will simulate weather data and see if the algorithm can decode the data correctly.
- We will need to check which data give more percentages in the calculation of the nearest forecast, and which ones give less.
- We will examine the differences between the regions and bridge the gap by adding the new properties to the algorithm's computation database.

### Development
we will develop the algorithm in the agile method for an easy way to follow up on our project.
Our project will be accompanied by a project management system at Github.

**Tools**:
The algorithm will be written in Matlab.

**Deployment**: 
Deployment of the project It is planned that the initial development of an algorithm for the impact of the weather in one area will be ready until 30.4.19.

The second part of the development is an extension of the climate impact algorithm for two major continents planned to 31.7.19.

**Initial Architecture**![rain (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/initial%20diagram.JPG)

**Testing Strategy**:

To test the algorithm's correctness, we will run the algorithm on historical data, which means we run the test over last year figures are based on two years ago. And we would like to get the results we have of the last year.

