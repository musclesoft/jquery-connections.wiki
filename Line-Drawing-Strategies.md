## Bending
1. From the first element given
2. Go up or down to the second element
3. Then go left or right to the second element

This order will ensure control points can be instructed to always result in straight
lines, and not depend on the elements' relative positions.
(Control points are zero-sized elements connected on both sides.)

It will also make *Down, Right* the default bending,
if the 2nd element is positioned down right (and connecting in DOM order.)
A common example is a list header control point connected to the list's items.

## Endpoints
1. Connect center points of the two elements' edges by a bent line
2. If one of the two elements would partially cover the line, choose two points on parallel edges for a straight line
