## Software Requirements Specification.
### introduction:

The project forms Genesis - global earth, low latency, extreme broadband satellite access;

The purpose of the project is to develop a model for predicting weather and improving communication broadband characteristics for satellite LEO, by deep learning.
The software product will be display as an algorithm in Matlab environment, which describes the solution to the situation.


**Scientific Background**: There is a decline in the communication channel Earth-space, in relation to a general decline in space, It's caused by the following symptoms:
- Attenuation by atmospheric gases.
- Attenuation by rain, precipitation, and clouds.
- Attenuation by sand and dust storms.
- Attenuation of fog.

![gass (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/gass.JPG)

![cloud (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/cloud.JPG)

![rain (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/Final-project/blob/master/rain.JPG)

**Advantages**:
There are quite a few adaptive techniques that solve the problem of atmospheric effects by satellite delay or leaving blank margins in each calculation to keep the system stable.

Our solution will work with the self-learning system. The assumption is that with a prediction algorithm, the system margins can be significantly reduced, thereby improving the efficiency of the system by tens of percent.

This algorithm can also serve as a basis for the decision-making mechanism for future beneficial routes.

This mechanism can improve the conventional methods of SITE DIVERSITY both in the soil and in the satellite to improve communication system performance.

### Defining the problem:
In order to increase the economic efficiency of the satellite communications projects, there is a need to increase the throughput to the network while maintaining low increases.
This goal can be achieved by increasing:
-The number of ground stations and satellites that serve the network.
-Bandwidth usage and high data transfer.
Because increasing the number of stations and satellites harms the economic model of the network.

**The reasonable solution is** - increasing the throughput that can be produced from any ground station and satellite.

The proposed solution - the premise is that with the prediction algorithm it will be possible to lower the perimeter margin significantly. And by this improve system efficiency by tens of percent 1dB -2dB.

Predicting performance and improvement will be performed using an algorithm that simulates the weather, and its impact on the performance of the communication channel.

The data on which the algorithm will be based will be historical data of rainfall, fog and snow temperatures, and other effects that can cause frequency disruptions.

**The goal of research to develop algorithms is based on deep learning that will enable forecasting and improving the performance of the satellite communication system.**


**Review**:

In the continuation of the document, we will detail the planning process. We'll see this by showing the main user scenario that will be most commonly used by stakeholders.

Also, we will detail the requirements for the software being built.
Description of the main formal use cases. Below we'll talk about the other requirements - user stories.

We will describe the functional option available to the user using diagrams that show in a general way. In addition, we'll outline the environmental requirements - including hardware requirements and work environment in which we work, database, and software programs which we use.

Finally, we will detail the known requirements that we would like to clarify with the customers.

### Environmental requirements: Matlab software.
**An interested party and its purpose**: Genesis and its goal are: to streamline the satellite transmission by maximizing the bandwidth usage of existing infrastructure.






