## Software Requirements Specification.
### introduction:

The project forms Genesis - global earth, low latency, extreme broadband satellite access;

The purpose of the project is to develop a model for predicting weather and improving communication broadband characteristics for satellite LEO, by deep learning.
The software product presented is an algorithm in the Matlab environment, which describes the solution to the situation.

Scientific Background: There is a decline in the communication channel path-Earth space, in relation to a general decline in space. Is the sum of the various contributions as follows:
- Attenuation by atmospheric gases.
- Attenuation by rain and other precipitation and clouds.
- Attenuation by sand and dust storms.
- Attenuation of fog.

![gass (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/gass.JPG)

![cloud (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/cloud.JPG)

![rain (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/rain.JPG)

### Defining the problem:
In order to increase the economic efficiency of the satellite communications projects, there is a need to increase the throughput to the network while maintaining low increases.
This goal can be achieved by increasing:
-The number of ground stations and satellites that serve the network.
-Bandwidth usage and high data transfer.
Because increasing the number of stations and satellites harms the economic model of the network.

**The reasonable solution is** - increasing the throughput that can be produced from any ground station and satellite.

The proposed solution - the premise is that with the prediction algorithm it will be possible to lower the perimeter margin significantly. And by this improve system efficiency by tens of percent 1dB -2dB.

Predicting performance and improvement will be performed using an algorithm that simulates the weather and its impact on the performance of the communication channel.

The data on which the algorithm will be based will be historical data of rainfall, fog and snow temperatures, and other effects that can cause frequency disruptions.

