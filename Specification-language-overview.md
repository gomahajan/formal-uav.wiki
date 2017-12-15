#Specification language for data muling systems

Specifies a system with a single UAV maintaining many low-power, finite memory sensors.

Include each of the following sections, in order:

###Constant definitions

`#define [var] [value]`


###Sensor positions:

`#sensors`

`x[id] = [pos]` - example: `x0 = 10`


###Complete dynamics

`#complete_dynamics`

```
{ mode [id]:
     uav: [mode-name]
     queue: [mode-name]
}
```

