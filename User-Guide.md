# User Guide

## Anatomy of a .jscad File

A .jscad file has to have at least one function defined, the ``main()``, which has to return a CSG object:
<pre>
function main() {
   return sphere();
}
</pre>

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
scale(2,obj);
scale([1,2,3],obj);
obj.scale([1,2,3]);
</pre>

###Rotate
<pre>
rotate([90,15,30],obj);
rotate(90,[1,0.25,0.5],obj);
obj.rotate([90,0,15]);
</pre>

###Translate
<pre>
translate([0,0,10],obj);
obj.translate([0,0,10]);
</pre>

###Union
<pre>
union(sphere(1),cube(0.5));
</pre>
multiple objects can be added, also arrays.

object-oriented:
<pre>
sphere(1).union(cube(0.5));
</pre>

###Intersection
<pre>
intersection(sphere(1),cube(1));
</pre>
multiple objects can be intersected, also arrays.

object-oriented:
<pre>
sphere(1).intersect(cube(1));
</pre>

###Difference (Substraction)
<pre>
difference(sphere(1),cube(1));
</pre>
multiple objects can be differentiated (subtracted) from the first element, also arrays.

object-oriented:
<pre>
sphere(1).difference(cube(1));
</pre>

## 2D Primitives

###Circle

###Rectangle

### Polygon

## 2D Transformations

