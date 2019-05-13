Kept track of notes from tracing Vertexer code.  Correctness not guaranteed, so please be skeptical if using this as a guide to the vertexer.

## Top level event processes
* pubs uses dlleepubs/downstream/cfg folder to collect vertex/tracker configurations
* code starts in `LArCV/app/LArOpenCVHandle`
* uses a chain of `LArCV::Process` inside a `LArCV::ProcessDriver`
* first part of chain involves many `larcv::Process`es preparing inputs for vertexing code
* meat of code is in LArbysImage which calls LArOpenCV process chain.
* after `LArbysImage` there are a number of Ana processors to collect information for study

## LArbysImage

* collects input information and passes it to an instance of `LArOpenCV::ImageClusterManager`
* `ImageClusterManager` is also a processor chain for laropencv dramework objects
* passes different sets of images to the imageclustermanager
* each image is in laropencv is represented by `cv::Mat` and a `larocv::ImageMeta`
* `LArbysImageMaker` inside `LArbysImage` provides tools to produce certain images and to extract the (cv:Mat,larocv::ImageMeta) pairs from those images. These are passed to the vertexing code.

## ImageClusterManager

chain from

    prod_fullchain_ssnet_combined_newtag_base_c10_union_server.cfg

short description of 

* `SuperClusterMaker` dilate, blur, contour. Forms contour from ADC images. Assumes 3 planes. {input: ADC images; output: contours}
* `TrackVertexSeeds`: HIP/MIP clustering (not using the output of SuperClusterMaker(?)). Then add these into one contour list. Do defect-analysis for each contour. For each contour, produce list of {atomics,  defects,pca-lines for atomics}. Several ways to make vertex seed: (1) inflection points on contours (2) defector points on contours (3) intersection of pca-lines from atomics. {input: ADC image; output: VertexSeed2DArray, TrackClusterCompoundArray}
* `TrackVertexEstimate` (calls `TrackVertexScan2D`): collect 2d vertices on each plane from TrackVertexSeeds. Make seed pairs across 2-planes.  Use `TrackVertexScan2D::AnalyzePlane` to "Scan points in seeds_v and find the local minimum of two angles made by local pcas vs circle center and crossing points on circle."  Also match using similar times. {inputs: ADC, VertexSeed2DArray from above; output: Vertex3DArray}
* `TrackVertexScan`: collect 3D vertices from above. Also, by forming time-matched 2 plane vertices. Use `AlgoClass::VertexScan3D` to form set of final vertices.
* `ShowerPlaneSeeds`:collect track and adc image. contour track image. Find track edges using furthest point algorithm. Seed as vertex. Look for one-track-one-shower cluster by asking if circle around track edge seed passes through shower pixel. {inputs: adc, track, shower image; output: VertexSeed2DArray}
* `ShowerVertexScan`:collect 2d seeds and match across planes {inputs: vertexseed2darray; outputs: Vertex3DArray}
* `VertexParticleClusterMaker`:
* `CombineVertex`:
* `MatchOverlap`:
* `ShapeAnalysis`:
* `MatchAnalysis`:
* `SecondShowerAnalysis`:

## Final output

`LArbysImage::StoreParticles` stores the data from LArOpenCV, grabbing the data from

*  `CombineVertex` which provides the final 3D vertices
* `MatchOverlap` provides the particles attached to each vertex, represented as pixel2d clusters for each plane

A pgraph object provides list of the particles found for each vertex. The index of the particle associated to it is stored as a list of indices to the pixel2dcluster array. One can get that list via:

```
const std::vector<size_t>& ClusterIndexArray() const { return _pcluster_idx_v; }
```

## Ana Output

* Flat ROOT trees are provided for root or pandas analysis.  
* VertexTree: provides information for each vertex
* EventVertexTree: provides summary about vertices found.

```
root [8] VertexTree->Scan("run:subrun:event:entry:vtxid:x:y:z:npar")
************************************************************************************************************************
*    Row   *       run *    subrun *     event *     entry *     vtxid *         x *         y *         z *      npar *
************************************************************************************************************************
*        0 *      5121 *         3 *       176 *         8 *         0 * 259.01473 * 106.38491 * 84.050003 *         1 *
*        1 *      5121 *         3 *       179 *        10 *         0 * 180.08039 * -16.97634 * 798.84997 *         2 *
************************************************************************************************************************
```