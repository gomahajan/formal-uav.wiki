# Specification language for data muling systems

Specifies a system with a single UAV maintaining many low-power, finite memory sensors. Mostly whitespace insensitive.

Include each of the following sections, in order:

### Constant definitions

`#define [var] [value]`

### Variable domains
`#domain x [0,100]` with any real-valued inclusive domain

Default for all unassigned variables is [0,100] 

### Initial params
Initial values for various params:

p0,p1: invariant

p2,p3: guards for switching modes (by default, all sensors are initialized to same value)

```
p0 = 10
p1 = 14
p2 = 5
p3 = 72
```

### Complete dynamics
Used to related the modes of the uav and the modes of the sensor
```
#complete_dynamics
mode [id]: // id must be an int
     uav: [mode-name]
     sensor: [mode-name]

```
### UAV dynamics
```
#uav
[mode-name]:
    d/dt(x) = [formula]
    d/dt(b) = [formula]
```

### Sensor dynamics (one instance per sensor)
```
#sensor [id] // identified with an int
x = [position] // x-position of relevant sensor
[mode-name]:
    d/dt(q) = [formula]
```

### Other
`// this is a comment`