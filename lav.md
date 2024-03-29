# 5. The List of Active Vertices LAV

##### _LAV

After initialization, the attribute `self.head` of the class `_LAV` holds a circular double-linked list of active vertices (LAV) of one contour of the polygon to be processed (its perimeter or one of the holes). The nodes of this linked list are instances of the class `_LAVertex`, which uses its attributes `self.prev` and `self.next` as forward and backward links of the list. The list is circular, so LAV needs only one anchor, `self.head`. Its attribute `self.lav` of the nodes is a back pointer to the instance of `_LAV`.

The contents of LAV are the vertices of the currently active contour and are subject to change during the process, hence the name. A LAV can be initialized either by a list of edges (class `Edge2`) or by the linked list of another LAV, two class methods are provided for this. A method `unify` provides the possibility to cut out a part of the list between two vertices and glue these to one vertex.

##### _LAVertex

Instances of `_LAVertex` form the nodes of the list of active vertices in a `_LAV` instance. In addition, it holds self.point (its position), and references to the previous and next edges (plus their unit vectors, which are called *creator vectors*). Finally, it provides properties, like the bisector between its edges (an instance of `Ray2`) and the boolean `is_reflex`. The latter is true, if the inner angle of the contour is greater than 180°.

The most important method of `_LAVertex` is `next_event`. This method analyzes the vertex and its edges and yields an edge event (`_EdgeEvent`), if the vertex is not reflex, or, possibly, a split event (`_SplitEvent`), if the vertex is reflex.

##### The method `next_event()`

The method creates always one or two edge events, as shown in the image below. If the vertex is reflex, an additional test my produce e split event. The method finally returns the event with the shortest distance (defined below).

<img src="images/edge_event.png" width="400">

For each vertex _V<sub>i</sub>_, compute the intersections _i_prev_ and _i_next_ of its bisector _b<sub>i</sub>_ (red dotted line) with the bisectors _b<sub>i-1</sub>_ and _b<sub>i+1</sub>_, starting at the adjacent vertices _V<sub>i-1</sub>_ and  _V<sub>i+1</sub>_. Store each intersection point together with its distance to the corresponding edge line and its endpoints as an edge event (`_EdgeEvent`) and add it to the result list of `next_event`.

If the vertex _V_ is reflex, sometimes an additional event can be created. The first step is to find a candidate vertex point _B_ and a corresponding opposite edge, as shown below.

<img src="images/split_event01.png" width="400">

All line segments _edge_ of the original polygon are traversed and tested if they can be an opposite line segment of the vertex _V_. The egde _selfedge_, adjacent to _V_, which is less parallel to _edge_ is selected, to avoid parallel lines. The intersection (green circle) of this edge line (red dotted line) with the potential edge line _e_ is calculated. The candidate _B_ for the split event is then the intersection of the bisector at _V_ and the bisector of this green intersection point, if it exists.

<img src="images/split_event02.png" width="800">

As shown above, a test, whether the candidate point _B_ lies in the area bounded by the currently tested _edge_ and by the bisectors leading from the vertices at both ends of this line segment (red gradient), decides whether _B_ is a split event_B_ to be a split even. If it passes this test, store the point _B_ together with its distance to the opposite edge line and the vertex _V_ as split event (`_SplitEvent`) and add it to the result list of `next_event`.

Finally, the method `next_event` returns the event from it result list, that has the smallest distance between the event position and the vertex position.
