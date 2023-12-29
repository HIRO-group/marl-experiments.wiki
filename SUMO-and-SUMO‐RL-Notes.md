Notes and relevant documentation regarding the SUMO traffic simulator and the sumo-rl python wrapper for the environment.

# SUMO
## Homepage
[https://eclipse.dev/sumo/](https://eclipse.dev/sumo/)

## Notes
* `speed` configuration parameter
  * Example usage [here](https://github.com/HIRO-group/marl-experiments/blob/main/nets/2x2grid/2x2.net.xml#L33)
  * Please note that even though the car-following parameters are describing values such as max. acceleration, or max. deceleration, they mostly do not correspond to what one would assume. The maximum acceleration for example is not the car's maximum acceleration possibility but rather the maximum acceleration a driver choses - even if you have a Jaguar, you probably are not trying to go to 100km/h in 5s when driving through a city.
    * Reference [here](https://sumo.dlr.de/docs/Definition_of_Vehicles,_Vehicle_Types,_and_Routes.html#available_vehicle_attributes:~:text=of%20the%20lane-,Vehicle%20Types,%23,-A%20vehicle%20is)


***
# SUMO-RL
## Homepage
[https://github.com/LucasAlegre/sumo-rl/tree/main](https://github.com/LucasAlegre/sumo-rl/tree/main)

## Notes
* 

