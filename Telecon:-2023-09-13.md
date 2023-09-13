### 2023/9/13 Meeting

#### Updates

* Nicole working on adding a check for global unique domain IDs in Ascent
  * Found a bug in amrex library
    * Needed to add some ID offsets within the amrex to conduit/blueprint conversion

* Nicole did a preliminary build against VTKm's 2.1-rc on Frontier
  * Needed to update to Kokkos 3.7+
  * Looked like more tests than usual failed 
    * The new VTKm failures could be due to the slice fix
    * Need to update baselines

* Cyrus working on Conduit spack updates then will move to Ascent

* Experiencing artifacts in WarpX renderings
  * Turns out this has been happening for a while
  * Cyrus thinks it has to do with structured grids


#### Discussion



