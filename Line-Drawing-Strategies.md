## Bending
1. From the first element (<code>from</code>)
2. Go up or down to the second element (<code>to</code>)
3. Then go left or right to the second element (<code>to</code>)

This order will ensure control points (zero-sized elements, in this case connected to two elements) can be instructed to always result in straight lines, without depending on the elements' relative positions.

It will also make *Down, Right* the default bending, if the 2nd element is positioned down right (and connecting in DOM order.)
A common example is a list header control point connected to the list's items.

## Endpoints
1. Connect center points of the two elements' edges by a bent line
2. If one of the two elements would partially cover the line, choose two points on parallel edges for a straight line
