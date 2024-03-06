### 2024/3/6 Meeting

#### Updates

* Nicole: Working on particle advection seed placement
* Nicole: Working on a uniform grid resampling filter 
* Nicole needs to start working on Material Interface Reconstruction in Ascent for CEA/NNSA due Q2Y24.
  * Wording: "Implement material interface reconstruction in VTK-m for Ascent"
* User from National Center for High Technology was having issues using expressions
  * Added a new filter to create a derived field that is a power of the original field 
  * Still may be having issues not getting the derived field results from the expression
  * Noticed interesting query workflow: Queries always happen first if unattached to a pipeline, if attached to pipeline the results go nowhere. 
  * Need to formalize Query vs. Expression use cases and workflow
* Nicole: Working on a uniform grid resampling filter
* Cyrus completing CI spack changes when he can (waiting on Umpire?)
* We plan to release Ascent 0.9.3 in March?


#### Discussion
* When to meet? How often? 

* Old:
  * Ping Abhishek about particle stuff he did and getting it into ascent

  * Meghanto's PR for sampling we need to get in. (Sampling is also in VTK-m, so we would need to migrate some changes there as well)

  * UO still working on ARMWind use cases for KPP3+1

  * Meghanto's has Python extract to create GLFTs (only works for iso surfaces)

  * Possible future: Manish to get shadow volume rendering into ascent