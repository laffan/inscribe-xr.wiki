If it is nested with another <Grab> set isNested to true.

To fix specific axes:
fixed : {
x: false,
y: false,
z: false
}

To set certain limits :
limits : {
x: [-10, 10],
y: [-10, 10],
z: [-10, 10]
}

also

grabStart
grabActive
grabEnd

All return the target group object