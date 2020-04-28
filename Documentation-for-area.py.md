**The only reason this is not archived is because it is still useful for people who only use `area.py`.**

**DISCLAIMER**: The area calculator is not 100% accurate.
We provide NO WARRANTY for any mistakes made due to this software.
Further info is in the LICENSE.md file.

### NOTE: This is no longer applicable unless you only want to download `area.py` or an older version of Palc. If you download the 0.5-stable release or later, you can just type `#`, and then it will redirect you. (In 0.5-omega and earlier it does not work.)

`area.py` is currently not too user-friendly.

While I work on making it interactive (only on my local machine), here is the documentation.

This page will stay on the wiki even after it is made interactive, for archival purposes.

## Equilateral triangle
Syntax: `equtri(<side_of_triangle>)`, replacing <side_of_triangle> with the length of the side of the triangle.

## Triangle with right angle
Syntax: `righttri(<base_of_triangle>, <height_of_triangle>)`, replacing <base_of_triangle> and <height_of_triangle> with the appropriate measurements.

## Acute triangle
Syntax: `actri(<length_of_side>, <length_of_side_2>, <length_of_side_3>)`, replacing <length_of_side> and the others with the proper measurements.

## Obtuse Triangle
Syntax: `obtri(<length_of_side>, <length_of_side_2>, <length_of_side_3>)`, replacing <placeholders> with the correct numbers.

## Square
Syntax: `sq(<side>)`, replacing <side> with the length of the side.

## Rectangle
Syntax: `rectangle(<base>, <height>)`, adding the proper numbers.
## Parallelogram
Syntax: `parallelogram(<base>, <height>)`, adding the measurements.
## Rhombus
Syntax: `rhombus(do, ds)`, replacing do with the first diagonal and ds with the second diagonal
## Trapezium
Syntax: `trapezium(a, b, h)`, replacing `a` and `b` with the parallel sides, and `h` as the height.
## Full circle
Syntax: `circle(r)`, replacing `r` with the radius of the circle
## Semicircle
Syntax: `semicircle(r)`, replacing `r` with the radius of the circle
## Circular sector
I cannot figure out what `a` is for, line 182 in `area.py` if anyone wants to help
## Ring
Syntax: `ring(ro, rs)`, replacing `ro` with the radius of the outer circle and `rs` with the radius of the inner circle
## Ellipse
Syntax: `ellipse(a, b)`, replacing `a` and `b` with the length of major and minor axis, respectively