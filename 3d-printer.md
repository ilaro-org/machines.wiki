![alt text](https://github.com/ilaro-org/machines/blob/master/wiki%20assets/witbox.png?raw=true)

### DATAFLOW - TOOLCHAIN
![alt text](https://github.com/ilaro-org/machines/blob/master/wiki%20assets/3dprintingtoolchain.png?raw=true)

### SLICER USE
[simplify 3d manual](https://www.simplify3d.com/wp-content/uploads/2015/06/S3D-Quick-Start-Guide-v3.pdf)

[more videos](https://www.simplify3d.com/support/videos/)

### GCODE REF
[reprap gcode list](http://reprap.org/wiki/G-code)

### STANDARD GCODE ROUTINES
PRE
```
G28 ; home all axes

M104 S[extruder0_temperature] ; async
M140 S[bed0_temperature] ; async
M109 S[extruder0_temperature] ; sync
M190 S[bed0_temperature] ; sync
```

POST
```
G28

M104 S0 ; turn off extruder
M140 S0 ; turn off bed
M84 ; disable motors
```

COLD
```
M302 S0 ; allow cold extrude
```
 
### KINEMATICS
 * [Cartesian](https://github.com/ilaro-org/machines/wiki/cartesian-kinematics)
 * [Delta](https://github.com/ilaro-org/machines/wiki/delta-kinematics)

### PROSTPROCESSING
[acetone vapour on abs](https://hackaday.com/2013/03/23/smoothing-3d-prints-with-acetone-vapor/)

### REFS
 * [Lia](https://www.liaworks.com/theprojects/filament-sculptures/)
 * [Nervous systems](https://www.google.es/url?sa=t&rct=j&q=&esrc=s&source=web&cd=14&cad=rja&uact=8&ved=0ahUKEwjN6sPMzNnYAhULvBQKHU6LDn8QFghrMA0&url=https%3A%2F%2Fn-e-r-v-o-u-s.com%2F&usg=AOvVaw2dCWTfMXPEHnbNwxmtrv2N)
 * thingiverse
 * instructables
 * ...
 * [wood temperature experiments](https://hackaday.com/2012/09/21/3d-printer-filament-made-of-wood/)
 * [support experiments](http://unfold.be/pages/skafaldo-materialise)
 * [litophane](https://en.wikipedia.org/wiki/Lithophane)
 * [3.5D](https://www.youmagine.com/designs/printing-in-3-dimensions-part-2)
 * [texture design](https://www.youmagine.com/designs/printing-glass-on-ultimaker)
 * [clay texture experiments](https://www.stoneflower3d.com/gallery/3na-chromatin-from-porcelain/)
 * [lightpainting](https://makezine.com/2014/06/14/3d-light-painting-with-a-3d-printer/)
 * [lightpainting 2](https://www.youtube.com/watch?v=5ntcVE3AQsg)
 * ink? glue? thermochromic? etc?
 * mill?

### Books
 * [3d printing things](http://shop.gestalten.com/printing-things.html)
 * [3d additivism cookbook](http://additivism.org/cookbook)
 * [3d printing handbook](https://www.amazon.com/3D-Printing-Handbook-Technologies-applications/dp/9082748509) 



