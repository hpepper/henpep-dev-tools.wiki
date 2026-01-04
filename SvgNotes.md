# SVG Notes

## Introduction

### References

* [](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Basic_Shapes)
* [](https://www.w3.org/TR/SVG/paths.html)

### Converting to png

* convert -background none <SVG_FILE> <PNG_fILE>
  * convert -background none beach_ball.svg beach_ball.png

### Basic shapes

#### Circle

circle cx="25" cy="75" r="20"/>

### Paths

* [](https://www.w3.org/TR/SVG/paths.html)

* A rx ry x-axis-rotation large-arc-flag sweep-flag x y
  * rx - radius for x
  * x-axis-rotation - rotation in degress
  * large-arc-flag -
  * sweep-flag -
  * x - x point to draw to
  * y - y point to draw to

#### quadratic Bezier curve

* path d="M x y  Q xc yc xe ye""
  * M - move absolute
  * Q - qubic bezier curve
    * xc xy - center point for lines
    * xe ye - end point of curve
      * start point is x y

#### cubic Bezier curve

* [Bézier Curves](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorials/SVG_from_scratch/Paths#b%C3%A9zier_curves)

* path d="M x y c dx1 dy1 dx2 dy2 dxe dye""
  * M - move absolute
  * c - cubic bezier curve
    * dx1 dy1 - the control point at the beginning of the curve.
    * dx2 dy2 - the control point at the end of the curve.
    * dxe dye - end point of curve
      * start point is x y

#### elliptical Arc curve

* [9.3.8. The elliptical arc curve commands](https://www.w3.org/TR/SVG/paths.html)
* [Elliptical Arcs with SVG](https://www.svgbasics.com/arcs.html)

* A rx ry x-axis-rotation large-arc-flag sweep-flag x y
  * Draws an elliptical arc from the current point to (x, y).
  * rx ry - the radii for each axis of the eclips
  * x-axis-rotation, how the ellipse as a whole is rotated, in degrees, relative to the current coordinate system.
  * large-arc-flag - '1', then one of the two larger arc sweeps will be chosen.
  * sweep-flag - '1', then the arc will be drawn in a "positive-angle" direction.
  * x y  - end point

#### Pie slice

```svg
<svg height="30" width="30">
    <circle r="15" cx="15" cy="15" fill="white" />
    <path d="M 28 22.5
    A 15 15, 0, 0, 0, 28 7.5
    L 15 15 Z" fill="yellow"/>
```

* M 28 22.5 - Move to the starting point of the arc
* A 15 15, 0, 0, 0, 28 7.5
  * 15 15 - radius
  * 0 - no rotation of the x-axis
  * 0 - large-arc-flag
  * 0 - sweep-flag
  * 28 7.5 - end of the arc
* L 15 15 - draw a line from the end of  the arc(28, 7.5) to 15,15
* Z - close path (draw a line from 15,15 to 28, 22.5(where the path started))

### Basic geometry

#### Lines

```svg
<svg version="1.1"
  width="300" height="120"
  xmlns="http://www.w3.org/2000/svg">

  <line x1="90" y1="102" x2="125" y2="20" stroke="black" fill="transparent" stroke-width="1" />
  <line x1="270" y1="102" x2="235" y2="20" stroke="black" fill="transparent" stroke-width="1" />
  <line x1="125" y1="20" x2="235" y2="20" stroke="black" fill="transparent" stroke-width="1" />

</svg>
```

## Trubleshooting

### convertion

#### convert turns path backgrounds block

Instead:

* render the svg in firefox
* screen capture the picture
* convert Pictures/Screenshots/Screenshot\ from\ 2023-05-29\ 12-00-32.png -transparent white transparent.png
