# User Guide

## 3D Primitives

###Cube

<pre>
cube();
cube(1);
cube({size: 1});
cube({size: [1,2,3]});
cube({size: 1, center: true});
</pre>

###Sphere

<pre>
sphere();
sphere(1);
sphere({r: 2});
sphere({r: 2, center: true});
sphere({r: 10, fn: 100 });
</pre>
whereas fn is the amount of segments to approximate a sphere (default 32).

###Cylinder

<pre>
cylinder({r: 1, h: 10});
cylinder({r1: 3, r2: 0, h: 10});
cylinder({start: [0,0,0], end: [0,0,10], r1: 1, r2: 2});
</pre>

###Torus
(not yet but coming)

## 3D Transformations

###Scale
<pre>
scale(1);
scale([1,2,3]);
</pre>

###Rotate
<pre>
rotate([90,15,30]);
rotate(90,[1,0.25,0.5]);
</pre>
###Translate

## 2D Primitives

###Circle

###Rectangle

### Polygon

## 2D Transformations