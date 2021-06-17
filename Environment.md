# Border router

Border router is needed to guarantee communication between sensors and actuators. Then it's needed to control the environment with the Cloud Computing application, thanks to CoAP protocol.

# Sensors

There are two different types of sensors: one to get the temperature and the other one to get field's humidity every 10 seconds. When we start the sensors, for the first 10 second they are off, then they are ready to start. 

# Actuator

The actuator is the sprinkler, the object which releases wather under certain condition. The actuator can be turn off: in this case we can see the red led on and in this case the sprinkler doesn't release wather. If the actuator is on, it can release or not the wather, depending to the threshold setted in the sensor. For example, if the temperature getted by the sensor is higher the threshold than the sprinkler releases wather and the green led is on, while if the temperature getted by the sensor is lower the threshold than the sprinkler temporarily doesn't release wather and the yellow led is on.
