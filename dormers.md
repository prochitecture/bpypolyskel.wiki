# 6. Dormers

The detection of dormers and the construction of their events (`DormerEvent`) is done in the function `skeletonize`, before the event loop. In the event loop, an event handler in `SLAV` finally processes the dormer events and creates the `Subtrees` of the skeleton corresponding to these events.

#### Why an extra event?

Typically, dormers have four vertices with a sequence of right - left - left - right turns (*RLLR* ) in counterclockwise order and by angles of nearly 90°, as shown below.

<img src="images/dormer_event01.png" width="300">

This leads to a special effect during wave propagation, which is illustrated below. The vertices of the dormer move along their bisectors to the inside of the polygon (on the left, dotted lines with arrows), until they meet somewhere in the middle. The green lines merge into a single line that forms one of the edges of the skeleton. The orange lines merge into a single line that moves then upwards.

<img src="images/dormer_event02.png" width="800">

The blue edges in the image on the right are the correct edges of the skeleton. However, this is not what Felkel and Obdržálek's algorithm did. It continued one of the edges (shown by the red dotted line) upwards. Weird edges left the dormer and interacted with other edges and events in unpredictable ways, as shown in the following image. Therefore, we had to introduce the dormer event to handle these cases correctly.

<img src="images/dormer_event03.png" width="400">

#### Detection

The function `detectDormers` is used to detect dormers. The angles between consecutive egdes are measured by the cross-product of their unit-vectors. A string `sequence` of characters is generated. If the cross-product `cp > 0.99`, we have a left turn and the character '_L_' is inserted in `sequence`. If `cp < -0.99`, a right turn produces a '_R_', otherwise a '_0_' is inserted. The sequence _RLLR_ is detected by string pattern matching with the pattern `r"(?=(RLLR))"`, using positive lookahead to find overlapping patterns.

The matching pattern in `sequence` may overlap at the ends, such as <ins>LR</ins>LL000LL00<ins>RL</ins>, because the contour is circular. Therefore, the pattern matching is done in a string of two concatenated sequences. Now, the pattern matches somewhere in the middle, but still starts in the first half: LRLL000LL00<ins>RLLR</ins>LL000LL00RL.

Not all dormers are allowed to be processed. The first filter excludes dormers that share vertices (left image) or form the complete polygon (right image).

<img src="images/dormer_event04.png" height="200"> <img src="images/dormer_event05.png" height="200">

In addition, the following restrictions apply:

* The base width (edge between the '_L_') of the dormer is limited to 10 meters.
* The square lengths of the edge  _d<sub>1</sub>_ into and _d<sub>2</sub>_ out of the dormer must be approximately equal. This is achieved by limiting the contrast to _abs_(_d<sub>1</sub>_-_d<sub>2</sub>_)/(_d<sub>1</sub>_+_d<sub>2</sub>_) < 0.35.
* The edges on both sides of the dormer (the orange lines in the dormer wave image above, which will be merged later) must have a minimum length, depending on the direction of the rotation at their far ends. If they turn to the left ('_L_'), they must be at least 1.5 times the length of the base width, otherwise 0.125 of this length is sufficient. This is necessary to avoid conflicts with other skeleton edges.

If all these conditions are met, a dormer sequence is accepted and stored by the indices _k_ to _k+3_ of its vertices and the base width _w_ of the dormer, as shown below. A polygon may contain multiple dormers stored in the list `dormers`.

<img src="images/dormer_event06.png" width="300">

#### Creation the dormer event

In the function `skeletonize`, after the detection of the dormers by `detectDormers`, all edge- and split-events are created by the `next_event` function of `_LAVertex` as `initialEvents`. Normally, the vertices of a dormer create split events for the vertices _V<sub>k</sub>_ and _V<sub>k+3</sub>_ and an edge event for the vertex _V<sub>k+1</sub>_. In the function `processDormers`, this is tested, and if it is the case, the intersection of the bisectors of the vertices _V<sub>k</sub>_ and _V<sub>k+3</sub>_ is constructed as position of the dormer event, and its distance is determined to as _w/2_. A list of the events of the vertices _V<sub>k</sub>_, _V<sub>k+3</sub>_ and  _V<sub>k+1</sub>_ is prepared. The position, its distance and the list of these events is stored as an instance of `DormerEvent` in a list `dormerEvents`.

When it was possible to construct the dormer event, the four events from the vertices _V<sub>k</sub>_ to _V<sub>k+3</sub>_ are removed from `initialEvents`.
