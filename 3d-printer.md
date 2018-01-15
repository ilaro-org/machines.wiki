![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

### DATAFLOW - TOOLCHAIN
![alt text](https://github.com/ilaro-org/machines/blob/master/wiki%20assets/3dprintingtoolchain.png?raw=true)

### SLICER USE
[simplify 3d manual](https://www.simplify3d.com/wp-content/uploads/2015/06/S3D-Quick-Start-Guide-v3.pdf)

[more videos](https://www.simplify3d.com/support/videos/)

### GCODE REF
[reprap gcode list](http://reprap.org/wiki/G-code)

### STANDARD PRE and POST GCODE ROUTINES
```
G28 ; home all axes

M104 S[extruder0_temperature] ; async
M140 S[bed0_temperature] ; async
M109 S[extruder0_temperature] ; sync
M190 S[bed0_temperature] ; sync
```

```
M302 S0 ; allow cold extrude
```
 
### KINEMATICS
 * [Cartesian]()
 * [Delta]()

### PROSTPROCESSING
[acetone vapour on abs](https://hackaday.com/2013/03/23/smoothing-3d-prints-with-acetone-vapor/)

### REFS
lea
experimentos diamante
experimentos temperatura wood
experimentos soportes
litophanes
clay experiments

lightpaiting
ink? glue? 
mill?
termocromics? etc?

3d printing books - blablablab
3d printing projects - transmediale
thingiverse
instructables






