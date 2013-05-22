# The vision

In [this post](http://aloneinthehack.blogspot.com.es/2013/04/starting-to-explore-openenergymonitororg.html) I explained how this project emerged in my mind, I was interested in monitoring power usage at my home and commercial solutions were too expensive and/or didn't allowed me to customise them for my needs (closed protocols and so on). Then, after searching a bit in Google, I realised that I could do my own one. The idea continued maturing in my mind until what I am going to expose in this post.

What I am really interested in is to profile the energy usage at my home, not only power usage, so I expanded the idea to include other parameters. For the moment these are the parameters I want to monitor:

* Power usage (Voltage and Intensity RMS, Real and apparent power, Power factor, kWh)
* Gas (meter counter steps)
* Temperature
* Humidity
* Daylight (whether the day light is under/above a certain threshold)

I will design different devices (nodes) monitoring different parameters. They will be distributed across different rooms in my home and will be connected with a central unit via radio frequency (RF).  The central unit will act as a proxy between the nodes and the local area network (LAN) and with some of the Internet of Things (IoT) platforms available in the cloud.

These are the nodes that I will design:

* Power meter
* Gas meter
* Temperature monitor (for indoor)
* Temperature, humidity and daylight (for outdoor)

This will allow to analyse correlations between ambient parameters (temperature, humidity, daylight) and power or gas usage for example. I am sure there are quite a lot of analysis that can be performed with this data.

Following there is an schema of the general architecture:

![General architecture](http://1.bp.blogspot.com/-mvuwM1J7Vzc/UZk4gv3S0xI/AAAAAAAABbc/485yq3TA9S8/s1600/Home+power+profiling+architecture.png)