# 8. Post-Processing of the Skeleton
Once the event loop of `skeletonize` has finished, a list of `Subtrees` has been constructed, which in principle is the desired skeleton. Now a whole bunch of small effects, e.g. due to floating-point problems or small geometric inconsistencies or discrepancies, have to be cleaned up to get a proper result. This cleaning involves a lot of heuristics and includes some thresholds adapted to the main task of `skeletonize`, which is to build the shape of a hipped roof for buildings from OpenStreetMap. Therefore, it is important to use dimensions in meters for these buildings.

### 8.1. Merging Clusters, first part
Clusters are merged based on the `skeleton` (a list of `Subtrees`) and the `edgeContours`, which have been the input to the skeletonize function. The function `mergeNodeClusters` starts this process in `skeletonize`.

In a first step, all subtrees of the `skeleton`, that have the same `source`, are merged into one `Subtree` with the common `source` and the set of `sinks` of all individual subtrees. Its `height` is inherited from the first subtree.

Then, clusters are detected and processed in a loop, until no more clusters can be found. The steps in detail are as follows:

* During the first iteration or when clusters are found:
  * Collect all subtrees of the skeleton.
  * The function `findClusters` is used to find a set of cluster candidates. In principle, subtrees are searched that are closer than a threshold (set to 10 cm). However, this process is more complicated and will be discussed below.
  * The largest cluster candidate (the one with the largest number of points) is processed by the function `mergeCluster`. It merges the subtrees of the cluster candidate into one cluster, if possible. This function is also discussed in detail below.

A special shape called _apse_ is important within the `findClusters` function, so we will discuss it first.

#### Apses
Apses are circular structures, as shown as a skeleton in the left image below. They produce a cloud of edge events, but the short edges produce imprecise bisectors, so that the skeleton edges do not end in one point. The right image illustrates the result at the zoomed-in center of the circular arc on top of the left image. We did a lot of research to create and process something like an apse event, but without success. Therefore, only its center is used.

<img src="images/apse01.png" height="300"> <img src="images/apse02.png" height="300">

Apses are only detected along the outer contour of the polygon, not in holes. The detection is done with the function `detectApses`. A character string `sequence` is constructed from the vertices of the outline, with '_L_' for "low", when the edges turn less than 30° and a '_H_' for "high", when the angle is greater. A sequence of 6 or more low angles is considered an apse. The matching pattern in `sequence` may overlap at the ends, such as <ins>LL</ins>HHHHH<ins>LLLLL</ins>, because the contour is circular. Therefore, the pattern matching is done in a string of two concatenated sequences. Now, the pattern matches somewhere in the middle, but still starts in the first half: LLHHHHH<ins>LLLLLLL</ins>HHHHHLLLLL. It is found by string pattern matching using a pattern `r"(L){6,}".

The center of the apse, returned by `detectApses`, is the center of a circle fitted by three points, one at each end of the arc and one in the center.

#### Find Clusters
The function `findClusters` starts with a call to `detectApses`, because near apses, a special procedure may be required, as already discussed above. The input to the `findClusters` function is a list of cluster candidates `candidates`, the contour vertices `contourVertices` of the outer polygon boundary, and a threshold `thresh` (set to 10 cm). Again, the list of cluster candidates is evaluated in a loop:

* While there are cluster candidates in the list:
  * Take the first candidate in the list and use it as a _reference_. Create a list `cluster` and insert the reference candidate in this list.
  * Iterate through the remaining candidates and find the distance between the candidate's source node and the source node of the reference. If this distance is less than `thresh`, put the candidate in the `cluster` list and remove it from the list of cluster candidates `candidates`.
  * If the function `detectApses` has found apses (checked at the beginning of `findClusters`), the distances between the source nodes of the candidates collected in `candidates` to the apse centers is measured. If any of these distances is smaller than 3 m, the group in `candidates` is discarded and the while loop is continued with the next _reference_.
  * Else, all the sinks of the candidates in the list `cluster` are checked. Count the number of sinks, that are contour vertices. If there is only one such sink, continue the while loop with the next _reference_.
  * Next, the smallest distance between all the sinks (any combination) is found. If this minimal distance is larger than two times `thresh`, the group in the `cluster` list is considered as a cluster and collected in the result list of `findClusters`.

### 8.2. Merging Clusters, second part
The following images illustrate the process of merging cluster sources. The region marked by the red arrow in the left image is magnified in the middle image. Two subtree sources are about 4 cm apart, which is less than `thresh` (set to 10 cm). Merging them now means creating a single source and reasonably combining all the sinks, as shown in the right image. In this example, the merge creates a spike that will be removed later by the post-processing of the faces.

<img src="images/merged01.png" width="300"> <img src="images/merged02.png" width="300"> <img src="images/merged03.png" width="300">

As explained above, the function `findClusters` called in the function `mergeNodeClusters`, returns a set of subtrees with source nodes closer than `thresh`. Only the set with the maximum number of such nodes is processed in the while loop of `mergeNodeClusters`. The merging is done in the function `mergeCluster`.

#### Merge Cluster
The process of merging a cluster is illustrated below. The first step is to find the center of gravity of all source nodes of the subtrees to be merged (nodes 3, 6 and 7). It becomes the source node (node 19 on the right) of the new `Subtree`, its height is the average of their heights. Then, all sinks pointing to nodes outside the source nodes to be merged (these are 1, 2, 4, 5, and 8) become the sinks of the new `Subtree` (19), while the old subtrees are discarded.

<img src="images/merged04.png" width="600">

Finally, we need to redirect all the sinks of the subtrees outside the cluster that were pointing to one of the clustered nodes. For example, the green sources 1 and 2 pointed to sink 3 and now, they point to the new source 19. Lastly, the merged subtrees are removed from the skeleton, while the new (merged) subtree is inserted.

### 8.3. Remove Ghosts
The term _ghost edges_ is used in the literature for edges created near dormer-like shapes, such as the one on the left in this example:

<img src="images/ghosts01.png" width="400">

While our dormer detection and processing worked on the right, a ghost edge was created on the left. We assume that small floating-point differences are the cause, but this is not yet confirmed. We use a `removeGhosts` function to clean them up, and also to clean up some other impurities that remained up to here.

The algorithm sometimes creates loop edges. These are subtrees, where one or more sinks are identical to the source and therefore produce a loop. These are removed in a first step of `removeGhosts`.

The ghost edges discussed above appear as almost parallel subtree edges, as shown here:

<img src="images/ghosts02.png" width="300">

The subtree with `source A` has two sinks, `sink 0` and `sink 2`, which produce two almost parallel skeleton edges (red and cyan). If these are almost exactly parallel, the `sink 2`, which is the farther sink of the two is added to the sinks of `source B`, while both sinks are removed from `source A`. This removes the ghost edge. 

If these edges are almost parallel, but not quite, they can form a spike. Spikes are much easier to deal with in face post-processing. Therefore, in this case, only the intersections are checked. If the edge between `source A` and `sink 2` (the more distant sink) intersects any line between `sink 0` and any other sink in the complete skeleton, the same procedure as for ghost edges is executed.
