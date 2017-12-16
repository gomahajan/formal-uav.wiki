# Specification language for data muling systems

Specifies a system with a single UAV maintaining many low-power, finite memory sensors. Mostly whitespace insensitive.

Include each of the following sections, in order:

### Constant definitions

`#define [var] [value]`

### Variable domains
`#domain x [0,100]` with any real-valued inclusive domain

Default for all unassigned variables is [0,100] 

### Sensor positions:

```
#sensors
x[id] = [pos]`
```
example: `x0 = 10


### Complete dynamics
```
#complete_dynamics
{ mode [id]:
     uav: [mode-name]
     queue: [mode-name]
}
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
#sensor [id]
[mode-name]:
    d/dt(q) = [formula]
```


### Other
`// this is a comment`