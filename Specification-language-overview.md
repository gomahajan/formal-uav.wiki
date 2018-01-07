# Specification language for data muling systems

Specifies a system with a single UAV maintaining many low-power, finite memory sensors. Mostly whitespace insensitive.

Include each of the following sections, in order:

### Constant definitions

`#define [var] [value]`

### Variable domains
`#domain x [0,100]` with any real-valued inclusive domain. [,100] denotes [-INFTY,100]

Default for all unassigned variables is [0,100] 


### Complete dynamics (optional)
Used to related the modes of the uav and the modes of the sensor
```
#complete_dynamics
mode [id]: // id must be an int
     uav: [mode-name]
     sensor: [mode-name]

```
### Variables (optional)
```
#variables
[name] = [expression]
```
### UAV dynamics and control program
```
num_holes = x
#uav
[mode-name]:
    d/dt(x) = [formula]
    d/dt(b) = [formula]
    program {
    [predicates]
    }
```
program is optional when defining a UAV mode

### Sensor dynamics (one instance per sensor)
```
#sensor [id] // identified with an int
x = [position] // x-position of relevant sensor
[mode-name]:
    d/dt(q) = [formula]
```
### Invariant structure - defined without b/q indices
```
#invariant
((b >= p0) && (s1_q <= p1) && ((s2_q + p2) <= s1_q)) || ((b >= p3) && (s1_q <= p5) && ((s1_q + p4) <= s2_q))
```

### Other
`// this is a comment`