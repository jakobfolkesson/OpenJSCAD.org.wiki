# User Guide

Welcome to **OpenJSCAD.org User & Programming Guide**. Just for sake of providing context, **OpenJSCAD.org** is built on [OpenJsCad (Github)](http://joostn.github.com/OpenJsCad/), which itself was inspired by [OpenSCAD.org](http://openscad.org), and essentially provides a programmers approach to develop 3D models, in particular this enhancement is tuned toward creating models for 3D printing.

## Online vs Offline (Local) 

### Web Browser / GUI (Graphical User Interface)
**[OpenJSCAD.org](http://openjscad.org)** contains the editor for you, where you can edit online, and also edit off-line via your favorite editor (just drag & drop the .jscad file into the area indicated in the browser, and make sure Auto Reload [x] is selected).

### CLI (Command-Line Interface)

1. Install [NodeJS](http://nodejs.org/) (e.g. ``apt-get install nodejs``) and 
2. run ``make install`` in your OpenJSCAD/ folder, then continue with an example:

<pre>
% cd examples
% openjscad example000.jscad
% openjscad example000.jscad -otest.stl
</pre>

which creates ``example000.stl`` or ``test.stl``. 

## Anatomy of a .jscad File

A .jscad file has to have at least one function defined, the ``main()``, which has to return a CSG object:
<pre>
function main() {
   return union(sphere(), ...);
}
</pre>
or like this:
<pre>
var w = new Array();
function a() {
   w.push( sphere() );
   w.push( cube().translate([2,0,0]) );
}
function main() {
   a();
   return union(w);
}
</pre>

but this does **not work**:
<pre>
var w = new Array();
w.push( sphere() );
w.push( cube().translate([2,0,0]) );
function main() {
    return union(w);
}
</pre>
as all CSG creations, like 3D primitives, have to occur within functions which are called eventually through ``main()``.

## 3D Primitives

###Cube

<pre>
cube();                            // openscad like
cube(1);
cube({size: 1});
cube({size: [1,2,3]});
cube({size: 1, center: true});

CSG.cube();                        // object-oriented
CSG.cube({
  center: [0, 0, 0],
  radius: [1, 1, 1]
});
CSG.roundedCube({
  center: [0, 0, 0],
  radius: 1,
  roundradius: 0.2,
  resolution: 8,
});
</pre>

###Sphere

<pre>
sphere();                          // openscad like
sphere(1);
sphere({r: 2});
sphere({r: 2, center: true});
sphere({r: 10, fn: 100 });

CSG.sphere();                      // object-oriented
CSG.sphere({
  center: [0, 0, 0],
  radius: 2,                      // must be scalar
  resolution: 32
});
</pre>
whereas fn is the amount of segments to approximate a sphere (default 32, total polygons per sphere fn*fn).

**Note:** creating sphere(s) and then operate with them (e.g. union(), intersection() etc) slows down rendering / construction procedure due the large amount of polygons in use.

###Cylinder

<pre>
cylinder({r: 1, h: 10});            // openscad like
cylinder({r1: 3, r2: 0, h: 10});
cylinder({start: [0,0,0], end: [0,0,10], r1: 1, r2: 2, fn: 50});

CSG.cylinder({                      // object-oriented
  start: [0, -1, 0],
  end: [0, 1, 0],
  radius: 1,
  resolution: 16
});
CSG.cylinder({
  start: [0, -1, 0],
  end: [0, 1, 0],
  radiusStart: 1,
  radiusEnd: 2,
  resolution: 16
});
CSG.roundedCylinder({
  start: [0, -1, 0],
  end: [0, 1, 0],
  radius: 1,
  resolution: 16
});
</pre>

whereas fn is the amount of segments to approximate the circular profile of the cylinder (default 32).

###Torus
(not yet but coming)

## 3D Transformations

###Scale
<pre>
scale(2,obj);          // openscad like
scale([1,2,3],obj);    //      '' 

obj.scale([1,2,3]);    // object-oriented
</pre>

###Rotate
<pre>
rotate([90,15,30],obj);       // openscad like
rotate(90,[1,0.25,0.5],obj);  //    ''

obj.rotateX(90);              // object-oriented
obj.rotateY(45);
obj.rotateZ(30);
</pre>

###Translate
<pre>
translate([0,0,10],obj);  // openscad like

obj.translate([0,0,10]);  // object-oriented
</pre>

###Matrix Operations
<pre>
var m = new CSG.Matrix4x4();
m = m.multiply(CSG.Matrix4x4.rotationX(40));
m = m.multiply(CSG.Matrix4x4.rotationZ(40));
m = m.multiply(CSG.Matrix4x4.translation([-.5, 0, 0]));
m = m.multiply(CSG.Matrix4x4.scaling([1.1, 1.2, 1.3]));

// and apply the transform:
var cube3 = cube.transform(m);
</pre>

###Mirror
<pre>
mirror([10,20,90], cube(1)); // openscad like

var cube = CSG.cube().translate([1,0,0]);   // object-oriented

var cube2 = cube.mirroredX(); // mirrored in the x=0 plane
var cube3 = cube.mirroredY(); // mirrored in the y=0 plane
var cube4 = cube.mirroredZ(); // mirrored in the z=0 plane

// create a plane by specifying 3 points:
var plane = CSG.Plane.fromPoints([5,0,0], [5, 1, 0], [3, 1, 7]);

// and mirror in that plane:
var cube5 = cube.mirrored(plane);
</pre>

###Union
<pre>
union(sphere(1),cube(0.5));  // openscad like
</pre>
multiple objects can be added, also arrays.
<pre>
sphere(1).union(cube(0.5));  // object-oriented
</pre>

###Intersection
<pre>
intersection(sphere(1),cube(1)); // openscad like
</pre>
multiple objects can be intersected, also arrays.
<pre>
sphere(1).intersect(cube(1));   // object-oriented
</pre>
**Note:** intersection() (openscad like) vs intersect() (method, object-oriented)

###Difference (Substraction)
<pre>
difference(sphere(1),cube(1));    // openscad like
</pre>
multiple objects can be differentiated (subtracted) from the first element, also arrays.
<pre>
sphere(1).subtract(cube(1));      // object-oriented
</pre>
**Note:** difference() (openscad like) vs substract() (method, object-oriented)

## Expansion & Contraction
Expansion can be seen as the 3D convolution of an object with a sphere. Contraction is the reverse: the area outside the solid is expanded, and this is then subtracted from the solid. 

Expansion and contraction are very powerful ways to get an object with nice smooth corners. For example a rounded cube can be created by expanding a normal cube. 

Note that these are expensive operations: spheroids are created around every corner and edge in the original object, so the number of polygons quickly increases. Expansion and contraction therefore are only practical for simple non-curved objects. 

expand() and contract() take two parameters: the first is the radius of expansion or contraction; the second parameter is optional and specififies the resolution (number of polygons on spherical surfaces, per 360 degree revolution).
<pre>
expand(0.2, 8, difference(cube(2),translate([-0.3,-0.3,-0.3, cube(2))));

var cube1 = CSG.cube({radius: 1.0});
var cube2 = CSG.cube({radius: 1.0}).translate([-0.3, -0.3, -0.3]);
var csg = cube1.subtract(cube2);
var rounded = csg.expand(0.2, 8); 
</pre>

## Miscellaneous

### Color
<pre>
color([1,0.5,0.3],sphere(1));     // openscad like
color([1,0.5,0.3],sphere(1),cube(2));

sphere(1).setColor(1,0.5,0.3);    // object-oriented
</pre>

### Echo
<pre>
a = 1, b = 2;
echo("a="+a,"b="+b);
</pre>
prints out on the JavaScript console:
<pre>
a=1, b=2
</pre>

## 2D Primitives

###Circle

###Rectangle

### Polygon

## 2D Transformations

## Mathematical Functions
Following OpenSCAD compatible functions are available, aside of the Math.xyz() as of JavaScript:
<pre>
sin(a);                   // a = 0..360
cos(a);                   //     ''
asin(a);                  // a = 0..1, returns 0..1
acos(a);                  //       ''
tan(a);                   // a = 0..360
atan(a);                  // a = 0..1, returns 0..360
atan2(a,b);               // returns 0..360
ceil(a);
floor(a);
abs(a);
min(a,b);
max(a,b);
rands(min,max,vn,seed);   // returns random vectors of vn dimension, seed not yet implemented
log(a);
lookup(ix,v);             // ix = index, e.g. v = [ [0,100], [10,10], [20,200] ] whereas v[x][0] = index, v[x][1] = value
                          //    return will be linear interpolated (e.g. lookup(5,[ [0,100], [10,10], [20,200] ]) == 45

pow(a,b);
sign(a);                  // -1, 0 or 1
sqrt(a);
round(a);
</pre>

## Converting OpenSCAD (.scad) to OpenJSCAD (.jscad)

<table><tr><td width=50% valign=top>
<b>OpenSCAD (.scad)</b>
<pre>
union() {
      //cube(size=[30,30,0.1],center=true);
      translate([3,0,0]) cube();
      difference() {
         rotate([0,-45,0]) cube(size=[8,7,3],center=true);
         sphere(r=3,$fn=20,center=true);
      }
      translate([10,5,5]) scale([0.5,1,2]) sphere(r=5,$fn=50);
      translate([-15,0,0]) cylinder(r1=2,r2=0,h=10,$fn=20);
     
   for(i=[0:19]) {
      rotate([0,i/20*360,0]) 
      translate([i,0,0]) 
      rotate([0,i/20*90,i/20*90,0]) 
      cube(size=[1,1.2,.5],center=true);
   }
}
</pre>
</td><td valign=top>
<b>OpenJSCAD (.jscad)</b>
<pre>
function main() {  
   var cubes = new Array();
   for(i=0; i&lt;20; i++) {
      cubes[i] = rotate([0,i/20*360,0], 
         translate([i,0,0], 
         rotate([0,i/20*90,i/20*90,0], 
         cube({size:[1,1.2,.5],center:true}))));
   }
   return union(
      //cube({size:[30,30,0.1],center:true}),
      translate([3,0,0],cube()),
      difference(
         rotate([0,-45,0], cube({size:[8,7,3],center:true})),
         sphere({r:3,fn:20,center:true})
      ),
      translate([10,5,5], scale([0.5,1,2], sphere({r:5,fn:50}))),
      translate([-15,0,0], cylinder({r1:2,r2:0,h:10,fn:20})),
      cubes
   );
}
</pre>
</td></tr></table>

Essentially whenever named arguments in .scad appear func(a=1), translate it into func({a:1}), for example:

* .scad: ``translate([0,0,2]) sphere(size=2,$fn=50);``
* .jscad (1): ``translate([0,0,2], sphere({size:2,fn:50}));``
* .jscad (2): ``sphere({size:2,fn:50}).translate([0,0,2]);``

## See Also
**[OpenJsCad Object Oriented Programming Guide](http://joostn.github.com/OpenJsCad/)**