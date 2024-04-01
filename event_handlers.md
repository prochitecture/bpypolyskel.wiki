# 7. The Event Handlers

#### The Event Queue

The main task of the function skeletonize is to process the events to construct the wavefront during the shrinking process. The order of the events to be processed is given by a priority queue, an instance of `_EventQueue`. The `distance`, stored in each event, is used as a priority value; the smaller the distance, the higher the priority of the entry in the queue. Besides the usual methods of a priority queue, `_EventQueue` has a method `getAllEqualDistance`, that returns all events at the top of the queue, that have almost equal `distance` values.

The event queue is filled with the events from the list of initial events`initialEvents`.

#### The Event Handler Loop

As long as the event queue is not empty and as long as there are active vertices in `SLAV`, the function `getAllEqualDistance` of the event queue returns a list of one or more events. After a validity test, each of these events is processed by a corresponding event handler of `SLAV`. There are three such handlers, one for the edge event, one for the split event, and one for the dormer event. Each of these handlers returns as part of the skeleton a list of one or more `Subtrees` with the vertex as the source, and a list of none to several next events. The list of `Subtrees` is appended to the ouput list containing the final skeleton, while the new events are added to the event queue.

#### The Edge Event Handler

At an edge event, an edge shrinks to zero, making its neighboring edges adjacent. This is the task of the edge event handler in SLAV, shown in the figure below.

<img src="images/edge_event_handler.png" width="800">

The content of `_EdgeEvent` is its `intersection_point`, the adjacent vertices `vertex_a` and `vertex_b` and the `distance` from the adjacent edge and a reference to its instance of the list of active vertices `lav`. First, this double-linked list is redirected. This is done by the method `unify` of `_LAV`. It creates a new vertex at the event position `intersection_point` and redirects the links in the list so that the adjacency to the old edges is resolved. `vertex_a`and `vertex_b` are invalidated. A call to the method `next_event` of `LAV` for this newly created vertex may create a new next event.

The handler then creates a `Subtree` with the event position `intersection_point` `as source`, the positions of `vertex_a` and `vertex_b` as `sinks` and the event distance as `height`.

The next event, if any, is packed into a list and returned together with the Subtree as result.

#### The Split Event Handler

The split event holds the vertex _V_ as `vertex` (and its position as `vertex.point`), the `intersection_point` (the famous _B_), a reference `opposite_edge` to the opposite edge and the `distance` from _B_ to that egde. An example of this setup is shown in the left image below.

<img src="images/split_event_handler.png" width="800">

The process of the split event handler is demontrated in the right image above. The first step is to find a pair of vertices (_X_,_Y_) in all LAV's, that correspond to the endpoints of the opposite edge. If such a pair is found, the test for the point _B_ is repeated, as described for the method next_event of _LAV. The point _B_ must lie in the area bounded by the opposite edge and the bisectors leading from the vertices _X_ and _Y_ at both ends of this edge. This test is not drawn here. If no such pair is found, the split event failed and an equivalent edge event is expected to follow. The handler will return an empty result.

Now, create two new vertices _V<sub>1</sub>_ and _V<sub>2</sub>_ with the same coordinates as the intersection point B (these are plotted slightly separated in the drawing for visualization. Vertex _V<sub>1</sub>_ is connected between the predecessor _M_ of _V_ and the vertex _X_. _V<sub>2</sub>_ is connected between the successor _N_ of _V_ and the vertex _Y_, which is a starting point of the opposite line segment (see all red connections).
