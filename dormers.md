# 6. Dormers

The detection of dormers and the construction of their events (`DormerEvent`) is done in the function `skeletonize`, before the event loop. In the event loop, an event handler in `SLAV` finally processes the dormer events and creates the `Subtrees` of the skeleton corresponding to these events.

#### Why an extra event?

Typically, dormers have four vertices with a sequence of right - left - left - right turns (*RLLR* ) in counterclockwise order and by angles of nearly 90°, as shown below.

<img src="images/dormer_event01.png" width="400">

This leads to a special effect during wave propagation, which is illustrated below. The vertices of the dormer move along their bisectors to the inside of the polygon (on the left, dotted lines with arrows), until they meet somewhere in the middle. The green lines merge into a single line that forms one of the edges of the skeleton. The orange lines merge into a single line that moves then upwards.

<img src="images/dormer_event02.png" width="800">

The blue edges in the image on the right are the correct edges of the skeleton. However, this is not what Felkel and Obdržálek's algorithm did. It continued one of the edges (shown by the red dotted line) upwards. Weird edges left the dormer and interacted with other edges and events in unpredictable ways, as shown in the following image. Therefore, we had to introduce the dormer event to handle these cases correctly.

<img src="images/dormer_event03.png" width="400">

#### Detection

A separate function `detectDormers` is used to detect dormers.
